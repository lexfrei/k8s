# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Git Workflow Override

**IMPORTANT**: This repository allows direct commits and pushes to master branch.
- Direct push to master is ALLOWED and PREFERRED
- Feature branches are optional
- Pull requests are optional
- This overrides global CLAUDE.md Git workflow rules

## Kubectl Context

**CRITICAL**: ALWAYS use the `homelab` kubectl context when working with this cluster.

```bash
# All kubectl commands MUST use --context homelab
kubectl --context homelab get pods
kubectl --context homelab get nodes
```

- Context name: `homelab`
- API server: https://192.168.1.246:6443 (k8s-storage-01)
- Credentials: admin via client certificate

**Never run kubectl commands without specifying context** — this prevents accidental operations on wrong clusters.

## Repository Purpose

This is a Kubernetes cluster configuration for a single-node home cluster (1x x86_64 storage node) managed via GitOps with ArgoCD. The repository contains all Kubernetes manifests, Helm values, and ArgoCD application definitions for a production home cluster.

The sole amd64 node, `k8s-storage-01`, runs K3s `v1.37.2+k3s1` and serves both control-plane and workload roles. There are no worker-only nodes or control-plane HA.

## Architecture Overview

### GitOps Structure

The repository uses **ArgoCD's App-of-Apps pattern**:

- `argocd/meta/meta.yaml` - Root application that manages all other ArgoCD applications
- ArgoCD applications are organized by category in `argocd/` subdirectories:
  - `meta/` - ArgoCD self-management and projects
  - `infra/` - Infrastructure components (networking, storage, ingress)
  - `monitoring/` - Monitoring stack components
  - `workloads/` - User applications
  - `security/` - Authentication and secrets services
  - `smarthome/` - Smart home project definitions
  - `default/` - Default namespace applications
- Disabled/experimental applications are kept in `argocd-disabled/`

### Component Organization

- **`argocd/`** - ArgoCD Application manifests defining what to deploy
  - Each Application references either Helm charts or directories in `manifests/`
  - Applications use `automated` sync policy with `selfHeal: true` and `prune: true`
  - Organized by ArgoCD Projects (meta, infra, monitoring, security, workloads, smarthome, default)

- **`manifests/`** - Raw Kubernetes YAML manifests for applications
  - Each subdirectory contains manifests for a specific application
  - Referenced by ArgoCD Applications for deployment

- **`values/`** - Helm chart values files for infrastructure components
  - `argocd.yaml` - ArgoCD configuration including OIDC, server.insecure for Gateway TLS termination, and HTTPRoute configuration
  - `coredns.yaml` - CoreDNS configuration with custom cluster domain `k8s.home.lex.la`, split-horizon forwarding of `home.lex.la` to `192.168.1.1`, and AAAA suppression (`template IN AAAA . rcode NOERROR`)
  - `cilium.yaml` - Cilium CNI configuration (native routing, kube-proxy replacement, L2 announcements, Gateway API; Hubble Relay and UI disabled)

- **`charts/`** - Reserved for vendored upstream Helm charts when consuming them directly is not possible; currently empty

- **`secrets/`** - Bootstrap secrets (GPG encrypted)
  - `openbao-seal-key.yaml.asc` - OpenBao auto-unseal key (required before OpenBao starts)
  - `authelia.yaml.asc` - Authelia OIDC secrets (references OpenBao paths)
  - All other secrets migrated to OpenBao and managed via External Secrets Operator

### Core Infrastructure Stack

The cluster runs on K3s with these core components:

1. **DNS**: CoreDNS with custom cluster domain k8s.home.lex.la
2. **Networking**: Cilium CNI with native routing on 10.42.0.0/16
3. **Control Plane**: Single-node K3s server on k8s-storage-01 (no HA), with extractedprism local API proxy at 127.0.0.1:7445
4. **GitOps**: ArgoCD (self-managed via the meta application)
5. **Storage**: OpenEBS ZFS LocalPV on pool/* datasets; Longhorn is disabled
6. **Load Balancing**: Cilium L2 Announcements (LB IPAM) with dedicated IP pools
7. **Gateway API**: Cilium Gateway API for internal routing + Cloudflare Tunnel for public routing
8. **Certificate Management**: cert-manager with automatic Gateway API integration
9. **External DNS**: external-dns with Gateway API HTTPRoute support
10. **Monitoring**: Grafana operator, node-exporter, metrics-server
11. **Secrets Management**: OpenBao (Vault fork) with auto-unseal
12. **Secrets Sync**: External Secrets Operator (ESO) for OpenBao → K8s sync
13. **Authentication**: Authelia for SSO/OIDC (integrated with OpenBao)

Argo Workflows and Argo Events are not deployed; their Application definitions are in `argocd-disabled/`.

### Network Configuration

- **Router**: OpenWrt on `rr3kv1`, gateway and internal DNS at `192.168.1.1`, LAN `192.168.1.0/24`
- **Node uplink**: Wi-Fi `wls2`, node `k8s-storage-01` at `192.168.1.246`
  - Ansible manages network configuration; Wi-Fi credentials are in gitignored host vars, not public manifests
  - K3s `node-ip`, the extractedprism bootstrap endpoint, and the Ansible inventory/API endpoint must agree on `192.168.1.246`
  - Cilium `devices: "eno+,ens+,wl+"` includes the Wi-Fi uplink for BPF attachment and egress masquerading
  - The default route is static (`node_prep_wifi_gateway`), not taken from the DHCP lease: a lease route is lost for good when `wpa_supplicant` restarts on its own
- **Egress**: the router sends LAN traffic through a VPN (`awg0`) whose exit drops BitTorrent
  - Transmission binds to `192.168.1.253/32` (`node_prep_wifi_torrent_address`, set on `wls2` by Ansible); the router marks that source and routes it straight to the WAN (router config lives in the `piwrt` repository)
  - The node's own traffic and pod egress keep the DHCP address and go through the VPN
- **extractedprism**: Per-node TCP load balancer on `127.0.0.1:7445`
  - DaemonSet with hostNetwork, static bootstrap endpoint `192.168.1.246:6443` + dynamic EndpointSlice discovery
  - Cilium k8sServiceHost points to extractedprism (`127.0.0.1:7445`) instead of direct apiserver IP
- **Pod network**: `10.42.0.0/16` (Cilium native routing, no VXLAN tunnel)
- **Cilium kube-proxy replacement** for service load balancing and NodePort
- **Cilium L2 Announcements** for LoadBalancer IP allocation:
  - Internal Gateway pool: 192.168.1.250
  - Syslog pool: 192.168.1.50
  - Transmission pool: 192.168.1.252
  - ArgoCD API pool: 192.168.1.254
  - Default pool: 192.168.1.51–192.168.1.60
- **Dual Gateway setup** for HTTP/HTTPS routing:
  - **Public Gateway** (cloudflare-tunnel): via Cloudflare Tunnel
    - GatewayClass: `cloudflare-tunnel` (managed by cloudflare-tunnel-gateway-controller)
    - Traffic routed through Cloudflare Tunnel (no direct IP/port-forwarding)
    - Tunnel ID: 59db961d-3851-468a-bf80-4d39f942b9e0
    - Public hostnames: eta.lex.la, job.lex.la, wish.lex.la, share.lex.la, tools.lex.la (via ListenerSet), wpad.lex.la, authelia.lex.la, aleksei.sviridk.in, board.lexfrei.dev
    - DDoS protection via Cloudflare
  - **Internal Gateway** (cilium-gateway-internal): 192.168.1.250
    - GatewayClass: `cilium` (managed by Cilium)
    - **NOT port-forwarded** - accessible only from local network
    - Uses **wildcard listener** (*.home.lex.la) for simplified internal routing
    - Cloudflare DNS-only mode (grey cloud) - no proxy
    - Automatic HTTP→HTTPS redirect (301) via dedicated HTTPRoute
  - TLS certificates automatically managed by cert-manager via Gateway API integration
  - Supports wildcard certificates for *.lex.la, *.home.lex.la, *.k8s.home.lex.la, *.sviridk.in
- **External DNS**: two external-dns instances, both on the upstream chart
  - `external-dns` (Cloudflare provider, `kube-system`): publishes hostnames of HTTPRoutes attached to the `cloudflare-tunnel` Gateway plus `DNSEndpoint` CRDs; a resource is only picked up when it carries `external-dns.kubernetes.io/cloudflare-proxied: "true"` (the `--annotation-filter`). Since v0.22.0 the annotation prefix is `external-dns.kubernetes.io/` with no fallback to the old alpha prefix
  - `internal-dns` (OpenWrt webhook provider, `internal-dns` namespace): publishes `home.lex.la` names into the router's dnsmasq over ubus, from HTTPRoutes on the internal Gateway and from Services annotated with `internal-dns/hostname` (`--annotation-prefix=internal-dns/`). Ownership is a uci option on each record, so the TXT registry is off (`registry: noop`). Names it does not publish fall through to the router wildcard → 192.168.1.250
  - Internal DNS is served by OpenWrt at `192.168.1.1`; CoreDNS forwards `home.lex.la` there exclusively
- **Cluster domain**: `k8s.home.lex.la` (configured in K3s and CoreDNS)
- **Hubble**: Relay and UI are not deployed (`hubble.relay.enabled: false`, `hubble.ui.enabled: false`). The agent-side Hubble facility remains enabled in `values/cilium.yaml`; there is no Hubble web UI or Relay LoadBalancer.

## Key Commands

### Cluster Deployment

Bootstrap only: run these commands on the management machine after installing K3s through Ansible. Once ArgoCD is running, infrastructure changes must go through Git → commit → push → ArgoCD sync, not direct Helm upgrades or kubectl apply.

```bash
# Add Helm repositories
helm repo add coredns https://coredns.github.io/helm
helm repo add cilium https://helm.cilium.io/
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

# Install core components in order
helm install coredns coredns/coredns --namespace kube-system --values values/coredns.yaml
helm install cilium cilium/cilium --namespace kube-system --values values/cilium.yaml
helm install argocd argo/argo-cd --namespace argocd --values values/argocd.yaml --create-namespace

# Apply Cilium LB IP pools, L2 announcement policy, and Gateway
kubectl --context homelab apply --filename manifests/cilium/

# Deploy meta application (deploys all other applications via GitOps)
# This will deploy extractedprism (per-node API LB) and all other apps
kubectl --context homelab apply --filename argocd/meta/meta.yaml
```

### Working with ArgoCD Applications

**IMPORTANT**: Use the ArgoCD CLI to manage Applications. Do not edit Application resources directly with kubectl.

```bash
# Login to ArgoCD
argocd login api.argocd.home.lex.la:443 --sso --plaintext

# Check all ArgoCD applications
argocd app list

# View application details
argocd app get APP_NAME

# Sync a specific application (after GitOps changes)
# 1. Make changes in git repository
# 2. Commit and push
# 3. Sync meta app first (it manages all other apps)
argocd app sync argocd/meta
# 4. Sync target application
argocd app sync argocd/APP_NAME
```

**GitOps Workflow for Updates:**

1. Make changes in git repository (manifests, values, argocd definitions)
2. Commit and push to master
3. **CRITICAL**: When changing Application definitions (argocd/CATEGORY/*.yaml):
   - First sync meta app: `argocd app sync argocd/meta` or `kubectl --context homelab annotate application meta --namespace argocd argocd.argoproj.io/refresh=normal --overwrite`
   - Meta app will update Application CRDs in cluster
   - Then sync target app: `argocd app sync argocd/TARGET_APP`
4. When changing only manifests/values (NOT Application definitions):
   - Sync target application directly: `argocd app sync argocd/TARGET_APP`
5. Verify: `argocd app get argocd/TARGET_APP`

### Testing Changes

Before committing:

```bash
# Validate Kubernetes YAML syntax
kubectl --context homelab apply --dry-run=client --filename manifests/APP_NAME/

# Validate ArgoCD application
kubectl --context homelab apply --dry-run=client --filename argocd/CATEGORY/APP_NAME.yaml

# Check Helm values render correctly (for components using Helm)
helm template TEST_NAME CHART_NAME --values values/COMPONENT.yaml
```

### Secrets Management

Secrets are managed via **OpenBao** (Vault fork) and **External Secrets Operator (ESO)**:

- **OpenBao**: Central secrets store deployed in `security` namespace
  - UI: https://openbao.home.lex.la
  - Auto-unseal via static seal with key from `secrets/openbao-seal-key.yaml.asc`
  - KV v2 secrets engine at `secret/`
  - Kubernetes auth method for ESO

- **External Secrets Operator**: Syncs secrets from OpenBao to Kubernetes
  - `ClusterSecretStore` named `openbao` connects to OpenBao
  - `ExternalSecret` resources in each namespace define what to sync
  - Secrets refresh every 1 hour

- **Bootstrap secrets** in `secrets/` (GPG encrypted):
  - `openbao-seal-key.yaml.asc` - Required BEFORE OpenBao starts
  - `authelia.yaml.asc` - Uses path references to OpenBao secrets

```bash
# Check ExternalSecrets status
kubectl --context homelab get externalsecrets --all-namespaces

# Check ClusterSecretStore
kubectl --context homelab get clustersecretstore openbao

# View secret in OpenBao (requires root token or appropriate policy)
kubectl --context homelab exec --stdin --tty openbao-0 --namespace security -- bao kv get secret/PATH
```

### Ansible Node Management

The `ansible/` directory contains Ansible playbooks for node management. **Always use Ansible for node operations** instead of ad-hoc SSH commands.

```bash
# IMPORTANT: All ansible commands must be run from the ansible/ directory
cd /Users/lex/git/github.com/lexfrei/k8s/ansible

# Upgrade all nodes with automatic reboot if required (TRUSTED - use this by default)
ansible-playbook playbooks/upgrade-nodes.yaml

# Upgrade without automatic reboot (only if you need manual control)
ansible-playbook playbooks/upgrade-nodes.yaml --extra-vars "auto_reboot=false"

# Upgrade only control plane
ansible-playbook playbooks/upgrade-nodes.yaml --limit server

# Ad-hoc commands (must be from ansible/ directory for inventory and become)
ansible k3s_cluster --module-name shell --args "uname -r"
ansible k3s_cluster --module-name apt --args "name=PACKAGE state=latest"
```

**Configuration:**

- Inventory: `ansible/inventory/production.yaml`
- SSH user: `ansible` (with dedicated key `~/.ssh/ansible_ed25519`)
- Become: enabled by default (passwordless sudo)
- Single-node cluster: a node reboot interrupts the API and workloads; serial execution does not provide availability

**Trust auto_reboot:**

- The `upgrade-nodes.yaml` playbook handles reboots safely
- Nodes are upgraded sequentially (serial: 1)
- Reboot only happens if `/var/run/reboot-required` exists
- Post-reboot delay ensures node is ready before proceeding
- **Use `auto_reboot=true` (default) for routine upgrades**

### K3s Cluster Management (k3s-ansible)

K3s management uses the `k3s.orchestration` collection. Use `k3s.orchestration.upgrade` for the existing amd64 node; the full `site` deployment has a known amd64 issue and is not the routine upgrade path. Do not upgrade K3s over the cluster-hosted Cloudflare Tunnel; use a direct management connection.

```bash
# IMPORTANT: All ansible commands must be run from the ansible/ directory
cd /Users/lex/git/github.com/lexfrei/k8s/ansible

# Upgrade K3s on the single server
ansible-playbook k3s.orchestration.upgrade

# Reboot all nodes
ansible-playbook k3s.orchestration.reboot
```

**K3s Version:**

- Current version: `v1.37.2+k3s1`, defined in `ansible/inventory/production.yaml` → `k3s_version`
- Renovate does not track `k3s_version`; bump it by hand after reading the k3s release notes, including the packaged `manifests/` changes, not only the Kubernetes changelog
- K3s packaged Gateway API CRDs are disabled with `--disable=gateway-api-crd`; ArgoCD manages the experimental Gateway API CRDs required by Cilium
- Collection playbooks use FQCN format: `k3s.orchestration.<playbook>`

**Collection Installation:**

```bash
cd /Users/lex/git/github.com/lexfrei/k8s/ansible
ansible-galaxy collection install --requirements-file requirements.yaml
```

## Development Workflow

### Adding a New Application

1. Create manifests in `manifests/NEW_APP/`
2. Create ArgoCD Application in appropriate `argocd/CATEGORY/` directory
3. Reference the manifests directory in the Application spec
4. **Choose appropriate Gateway based on service accessibility**:
   - **Public services** (accessible from internet): Use `cloudflare-tunnel` Gateway
   - **Internal services** (home network only): Use `cilium-gateway-internal`
5. Create HTTPRoute resource:
   ```yaml
   # Example for PUBLIC service (via Cloudflare Tunnel)
   apiVersion: gateway.networking.k8s.io/v1
   kind: HTTPRoute
   metadata:
     name: your-app
     namespace: your-namespace
   spec:
     parentRefs:
       - name: cloudflare-tunnel
         namespace: cloudflare-tunnel-system
         sectionName: https
     hostnames:
       - your-app.lex.la
     rules:
       - matches:
           - path:
               type: PathPrefix
               value: /
         backendRefs:
           - name: your-service
             port: 80
   ```
   ```yaml
   # Example for INTERNAL service
   apiVersion: gateway.networking.k8s.io/v1
   kind: HTTPRoute
   metadata:
     name: your-app
     namespace: your-namespace
   spec:
     parentRefs:
       - name: cilium-gateway-internal
         namespace: kube-system
         sectionName: https-home-lex-la  # Wildcard listener for *.home.lex.la
     hostnames:
       - your-app.home.lex.la
     rules:
       - matches:
           - path:
               type: PathPrefix
               value: /
         backendRefs:
           - name: your-service
             port: 80
   ```
6. **For PUBLIC services**: Configure DNS in Cloudflare to point to the tunnel (automatic via cloudflare-tunnel-gateway-controller)
7. **For INTERNAL services**: Use existing wildcard listener `https-home-lex-la` (no Gateway changes needed)
8. Add your namespace to ReferenceGrant in `manifests/cilium/reference-grant.yaml` (for internal Gateway routes)
9. Commit and push - ArgoCD meta app will auto-deploy

### Modifying Infrastructure Components

1. Update Helm values in `values/COMPONENT.yaml`
2. For components with HTTPRoute support (e.g., ArgoCD), use built-in Helm chart configuration instead of manual manifests
3. Commit changes
4. ArgoCD will detect and sync changes automatically (selfHeal: true)

### Disabling Applications

Move ArgoCD Application manifest from `argocd/CATEGORY/` to `argocd-disabled/`

## Important Constraints

- ZFS pool on storage-01 is scrubbed monthly via `zfs-scrub-monthly@pool.timer` (ansible-managed in `playbooks/zfs.yaml`); `zfs-zed` runs and emails alerts on pool/disk errors
- K3s built-in components disabled: local-storage, servicelb, metrics-server, coredns, kube-proxy, flannel, traefik, gateway-api-crd
- Custom CoreDNS and Cilium replace default K3s networking
- **Architecture**: one amd64 node; use Ansible for node changes, not ad-hoc SSH configuration
- All changes deploy automatically via ArgoCD (selfHeal: true, prune: true)
- Domain references throughout use `lex.la` - must be updated for different domains
- Public services use Cloudflare Tunnel via cloudflare-tunnel-gateway-controller (GatewayClass: cloudflare-tunnel)
- cert-manager automatically manages certificates for Gateway API listeners
- TLS certificates issued via DNS-01 ACME challenge with Cloudflare API
- Gateway API provides modern, role-oriented routing instead of legacy Ingress
- **SECURITY**: Public Gateway uses Cloudflare Tunnel — traffic never touches local IP directly
- **SECURITY**: Internal Gateway uses wildcard (*.home.lex.la) since it's not exposed to internet
- **SECURITY**: Internal Gateway (192.168.1.250) MUST NOT be port-forwarded - local network access only
- **Cluster domain**: k8s.home.lex.la is configured in both K3s and CoreDNS, must be consistent across all components
- **extractedprism**: Per-node TCP LB DaemonSet (127.0.0.1:7445 → all control plane endpoints)
  - Cilium k8sServiceHost points to extractedprism (cannot be empty due to kube-proxy replacement)
  - Static bootstrap endpoints + dynamic Kubernetes EndpointSlice discovery
  - No CNI dependency at boot (hostNetwork + static endpoints)
- ArgoCD server.insecure MUST be true when behind Gateway with TLS termination
- ArgoCD HTTPRoute is managed via Helm chart values (server.httproute section), not manual manifests
- **ArgoCD dual-access architecture**:
  - **WebUI**: https://argocd.home.lex.la (via Gateway API with TLS termination)
  - **CLI/gRPC**: api.argocd.home.lex.la:443 (via dedicated LoadBalancer 192.168.1.254, plaintext)
  - Gateway uses HTTP/1.1 (breaks gRPC), LoadBalancer allows direct cmux access for CLI
- ArgoCD LoadBalancer uses dedicated IP pool `argocd-api-pool`; `api.argocd.home.lex.la` is published by internal-dns
- **ZFS Storage**: k8s-storage-01 (192.168.1.246) provides local ZFS storage via OpenEBS ZFS LocalPV
  - StorageClass `zfs-localpv`: native ZFS datasets, compression, thin provisioning
  - Static PVs for existing datasets: pool/lex, pool/dump, pool/transmission, pool/papermc-data
  - Dynamic PVs for workloads: OpenBao, Loki, VMSingle, Transmission config
  - Node-local only — pods using zfs-localpv are pinned to k8s-storage-01 via nodeAffinity
- **OpenBao**: Deployed in `security` namespace with static auto-unseal
  - Seal key stored in `secrets/openbao-seal-key.yaml.asc` (must exist before OpenBao starts)
  - Uses `zfs-localpv` StorageClass on k8s-storage-01
- **External Secrets Operator**: Deployed in `external-secrets` namespace
  - ClusterSecretStore `openbao` authenticates via Kubernetes auth method
  - All application secrets synced from OpenBao KV v2 (`secret/` path)
- **Authelia**: OIDC provider in `security` namespace
  - Configured clients: Grafana, ArgoCD, OpenBao
  - OIDC secrets stored in OpenBao, referenced via path in authelia config
  - Uses `claims_policies` to include groups in ID token (Authelia 4.38+ feature)
  - **Dex OIDC connector requires `insecureEnableGroups: true`** to read groups from ID token (name refers to stale data on refresh, not a security issue)

## Authentication Policy

**CRITICAL: All services MUST use OIDC authentication via Authelia. Local/password authentication is FORBIDDEN.**

- **ArgoCD**: Local admin login disabled (`admin.enabled: false`), OIDC via Dex → Authelia
- **Grafana**: Login form disabled (`disable_login_form: true`), OIDC via Authelia
- **OpenBao**: OIDC via Authelia
- When adding new services that support authentication, ALWAYS configure OIDC with Authelia
- NEVER enable local password authentication for any service
- Users and groups are managed in LLDAP; Authelia uses the LDAP backend
- RBAC policies reference Authelia groups (e.g., `admins` group → admin role)

## Renovate Configuration

Renovate extends the shared preset `github>lexfrei/renovate-config` (semantic commits, automerge, grouping, vulnerability alerts). `.github/renovate.json` only adds what is specific to this repository:

- Version pinning for all dependencies
- Extra labels: `major`, `minor`, `argocd`, `github-actions`
- File patterns for the `argocd` and `kubernetes` managers
- Custom managers: the k3s-ansible commit in `ansible/requirements.yaml`, `# renovate:` annotated image tags in ArgoCD applications, CNPG `imageName` values
- `ansible-galaxy` manager disabled
