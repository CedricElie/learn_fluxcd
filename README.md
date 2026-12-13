# learn_fluxcd

Modular, repeatable FluxCD GitOps layout for a multi-cluster GKE Autopilot fleet:
- Shared bases for platform **infra** (`infra/`) and **config** (`config/`)
- Shared Flux sync wiring (`fleet-sync/`) enforcing strict ordering: `infra → config → apps`
- Isolated per-cluster overlays & Helm-deployed **apps** under `clusters/<cluster>/`

## Repository Structure & Folder Usage

```text
GKE_CONFIG_FLEET_DEV/
├── infra/                                  # Shared fleet infra base (applied to ALL clusters first)
│   ├── kustomization.yaml
│   ├── namespace.yaml                      # platform-infra namespace
│   ├── network-policy.yaml                 # default-deny-ingress NetworkPolicy
│   └── cert-manager/                       # Official cert-manager Helm chart (charts.jetstack.io)
│       ├── kustomization.yaml              # configMapGenerator + kustomizeconfig.yaml
│       ├── kustomizeconfig.yaml            # Rewrites HelmRelease.spec.valuesFrom[].name with hash
│       ├── namespace.yaml
│       ├── helm-repository.yaml
│       ├── helm-release.yaml
│       └── values.yaml                     # GKE Autopilot-safe values (leaderElection in cert-manager)
├── config/                                 # Shared fleet config base (runs after infra is Ready)
│   ├── kustomization.yaml
│   ├── namespace.yaml                      # Shared namespaces (ck-text1, ck-text3)
│   ├── cluster-info.yaml                   # ConfigMap with substituted CLUSTER_NAME & ENV
│   ├── resource-quota.yaml                 # Default platform-quota (1000m CPU / 2Gi memory)
│   └── cert-manager/
│       ├── kustomization.yaml
│       └── cluster-issuer.yaml             # ClusterIssuer/selfsigned-issuer (uses cert-manager CRDs)
├── fleet-sync/                             # Shared Flux Kustomization wiring (infra → config → apps)
│   ├── kustomization.yaml
│   ├── infra-ks.yaml                       # path: ./GKE_CONFIG_FLEET_DEV/clusters/${CLUSTER_NAME}/infra
│   ├── config-ks.yaml                      # path: ./GKE_CONFIG_FLEET_DEV/clusters/${CLUSTER_NAME}/config
│   └── apps-ks.yaml                        # path: ./GKE_CONFIG_FLEET_DEV/clusters/${CLUSTER_NAME}/apps
└── clusters/
    ├── auto-cluster-01/                    # Self-contained cluster-01 settings
    │   ├── kustomization.yaml              # Lists ONLY `flux-system` and `fleet.yaml` (no double-reconcile)
    │   ├── flux-system/                    # Managed by `flux bootstrap`
    │   ├── fleet.yaml                      # CLUSTER_NAME=auto-cluster-01, ENV=dev → ./GKE_CONFIG_FLEET_DEV/fleet-sync
    │   ├── infra/
    │   │   └── kustomization.yaml          # Overlay → ../../../infra
    │   ├── config/
    │   │   ├── kustomization.yaml          # Overlay → ../../../config + patch
    │   │   └── resource-quota-patch.yaml   # Cluster-01 quota: 2000m CPU / 4Gi memory
    │   └── apps/                           # Isolated per-cluster Helm apps
    │       ├── kustomization.yaml
    │       └── podinfo/
    │           ├── kustomization.yaml      # configMapGenerator + kustomizeconfig.yaml
    │           ├── kustomizeconfig.yaml
    │           ├── namespace.yaml
    │           ├── helm-repository.yaml
    │           ├── helm-release.yaml       # Uses valuesFrom: ConfigMap/podinfo-values-<hash>
    │           └── values.yaml             # Cluster-01 Helm values (replicaCount: 2)
    └── auto-cluster-02/                    # Self-contained cluster-02 settings
        ├── kustomization.yaml
        ├── flux-system/
        ├── fleet.yaml                      # CLUSTER_NAME=auto-cluster-02, ENV=dev → ./GKE_CONFIG_FLEET_DEV/fleet-sync
        ├── infra/
        │   └── kustomization.yaml          # Overlay → ../../../infra
        ├── config/
        │   ├── kustomization.yaml          # Overlay → ../../../config + patch
        │   └── resource-quota-patch.yaml   # Cluster-02 quota: 1000m CPU / 2Gi memory
        └── apps/                           # Isolated per-cluster Helm apps
            ├── kustomization.yaml
            └── podinfo/
                ├── kustomization.yaml
                ├── kustomizeconfig.yaml
                ├── namespace.yaml
                ├── helm-repository.yaml
                ├── helm-release.yaml
                └── values.yaml             # Cluster-02 Helm values (replicaCount: 3)
```

| Folder | Purpose | Reconciled By |
| :--- | :--- | :--- |
| `infra/` | Shared infrastructure base (platform namespaces, network policies, `cert-manager` controller & CRDs). Changes roll out to **all** clusters automatically. | Cluster overlay `clusters/<cluster>/infra/` |
| `config/` | Shared cluster configuration base (default quotas, namespaces, `cluster-info`, `cert-manager` `ClusterIssuer`). Depends on `infra/` so CRDs & webhooks are Ready first. | Cluster overlay `clusters/<cluster>/config/` |
| `fleet-sync/` | Shared Flux `Kustomization` definitions (`infra-ks.yaml`, `config-ks.yaml`, `apps-ks.yaml`) routing each cluster to `clusters/${CLUSTER_NAME}/{infra,config,apps}` in strict order. | `fleet-sync` `Kustomization` (from each cluster's `fleet.yaml`) |
| `clusters/<cluster>/` | Self-contained cluster folder. Its root `kustomization.yaml` scopes `flux-system` to only `flux-system/` and `fleet.yaml`. | `flux-system` `Kustomization` |
| `clusters/<cluster>/flux-system/` | Flux bootstrap manifests (`gotk-components.yaml`, `gotk-sync.yaml`). Managed by `flux bootstrap`. | `flux-system` `Kustomization` |
| `clusters/<cluster>/infra/` | Cluster-specific infra overlay pulling `../../../infra` + optional cluster patches. | `infra` `Kustomization` (`wait: true`) |
| `clusters/<cluster>/config/` | Cluster-specific config overlay pulling `../../../config` + cluster config patches (e.g. `resource-quota-patch.yaml`). | `config` `Kustomization` (`dependsOn: [infra]`, `wait: true`) |
| `clusters/<cluster>/apps/` | Totally isolated per-cluster applications deployed via Flux Helm (`HelmRepository` + `HelmRelease` + `values.yaml`). Not shared across clusters. | `apps` `Kustomization` (`dependsOn: [config]`) |

### Reconciliation Flow

```text
GitRepository (flux-system, polls main every 1m)
  └─ Kustomization: flux-system (./GKE_CONFIG_FLEET_DEV/clusters/<cluster>)
       └─ Kustomization: fleet-sync (./GKE_CONFIG_FLEET_DEV/fleet-sync)
            ├─ Kustomization: infra  (./GKE_CONFIG_FLEET_DEV/clusters/<cluster>/infra)  [wait: true]
            │    └─ HelmRelease: cert-manager (installs CRDs, controller, webhook, startupapicheck)
            ├─ Kustomization: config (./GKE_CONFIG_FLEET_DEV/clusters/<cluster>/config) [dependsOn: infra, wait: true]
            │    └─ ClusterIssuer: selfsigned-issuer + ResourceQuota + cluster-info
            └─ Kustomization: apps   (./GKE_CONFIG_FLEET_DEV/clusters/<cluster>/apps)   [dependsOn: config]
                 └─ HelmRelease: podinfo (valuesFrom: ConfigMap/podinfo-values-<hash>)
```

---

## Key Patterns Used

### 1. Immediate Helm Upgrades on `values.yaml` Commits
Both `podinfo` (per cluster) and `cert-manager` (shared `infra/`) store Helm values in a plain `values.yaml` file and convert it to a hashed `ConfigMap` using Kustomize's `configMapGenerator` + `kustomizeconfig.yaml`:
- Editing `values.yaml` and pushing generates a new ConfigMap hash (e.g. `podinfo-values-8hfkt4bch7`).
- `kustomizeconfig.yaml` rewrites `HelmRelease.spec.valuesFrom[].name` with the new hash.
- Because `HelmRelease.spec` changes, `helm-controller` triggers an **immediate Helm upgrade** on the next Git sync (instead of waiting for the `10m` interval) and prunes the old ConfigMap.
- Flux `postBuild.substitute` also replaces `${CLUSTER_NAME}` and `${ENV}` inside `values.yaml`.

### 2. Fleet-Wide Platform Rollouts (`cert-manager`)
Adding `cert-manager` (`v1.21.3`) under `infra/cert-manager/` and `ClusterIssuer/selfsigned-issuer` under `config/cert-manager/` rolls out to **both** `auto-cluster-01` and `auto-cluster-02` with **zero changes inside `clusters/`**:
- `global.leaderElection.namespace: cert-manager` is set for GKE Autopilot compatibility (Autopilot restricts Leases in `kube-system`).
- `infra` (`wait: true`) waits for `cert-manager-startupapicheck` to pass before `config` (`dependsOn: [infra]`) creates `ClusterIssuer/selfsigned-issuer`.

### 3. Pinned Helm Chart Versions
All `HelmRelease` manifests pin exact chart versions instead of floating semver ranges to prevent silent drift or unexpected auto-upgrades across clusters:
- `cert-manager`: `v1.21.3` (`GKE_CONFIG_FLEET_DEV/infra/cert-manager/helm-release.yaml`)
- `podinfo`: `6.17.0` (`GKE_CONFIG_FLEET_DEV/clusters/<cluster>/apps/podinfo/helm-release.yaml`)

---

## 1. Bootstrap Flux on a Cluster

```bash
gcloud container clusters get-credentials auto-cluster-01 \
  --region <REGION> --project <PROJECT>

flux bootstrap github \
  --owner=CedricElie \
  --repository=learn_fluxcd \
  --branch=main \
  --path=GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01 \
  --personal
```

## 2. Onboarding an Additional Cluster (e.g. `auto-cluster-02`)

1. Point `kubectl` to the new cluster and bootstrap Flux:
   ```bash
   gcloud container clusters get-credentials auto-cluster-02 \
     --region <REGION> --project <PROJECT>

   flux bootstrap github \
     --owner=CedricElie \
     --repository=learn_fluxcd \
     --branch=main \
     --path=GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-02 \
     --personal
   ```
2. Pull the bootstrap commit and copy the cluster template (everything except `flux-system/`):
   ```bash
   git pull origin main

   cp GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/kustomization.yaml GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-02/
   cp GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/fleet.yaml         GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-02/
   cp -r GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/infra           GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-02/
   cp -r GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/config          GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-02/
   cp -r GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/apps            GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-02/
   ```
3. Customize `auto-cluster-02/`:
   - Update `CLUSTER_NAME: auto-cluster-02` in `clusters/auto-cluster-02/fleet.yaml`.
   - Adjust `clusters/auto-cluster-02/config/resource-quota-patch.yaml`.
   - Configure independent Helm apps & `values.yaml` under `clusters/auto-cluster-02/apps/`.
4. Commit and push to `main`.

## 3. Validate Locally (Dry-Run)

```bash
CLUSTER=auto-cluster-01 # or auto-cluster-02

# 1. Verify flux-system only manages flux-system + fleet-sync
flux build kustomization flux-system \
  --path ./GKE_CONFIG_FLEET_DEV/clusters/${CLUSTER} \
  --kustomization-file ./GKE_CONFIG_FLEET_DEV/clusters/${CLUSTER}/flux-system/gotk-sync.yaml \
  --dry-run | grep -A 5 -E "^kind: (GitRepository|Kustomization)$"

# 2. Verify fleet-sync renders infra, config, and apps pointing to ${CLUSTER}
flux build kustomization fleet-sync \
  --path ./GKE_CONFIG_FLEET_DEV/fleet-sync \
  --kustomization-file ./GKE_CONFIG_FLEET_DEV/clusters/${CLUSTER}/fleet.yaml \
  --dry-run

# 3. Verify each cluster layer builds cleanly
kubectl kustomize GKE_CONFIG_FLEET_DEV/clusters/${CLUSTER}/infra
kubectl kustomize GKE_CONFIG_FLEET_DEV/clusters/${CLUSTER}/config
kubectl kustomize GKE_CONFIG_FLEET_DEV/clusters/${CLUSTER}/apps
```

## 4. Commit, Push, and Verify

```bash
git add -A
git commit -m "Update fleet configuration"
git push origin main

# Optional: trigger immediate Git sync (otherwise Flux polls every 1m)
flux reconcile source git flux-system
flux get kustomizations

# Verify Stage 1: infra (platform-infra + cert-manager)
kubectl get ns platform-infra cert-manager --show-labels
kubectl get networkpolicy -n platform-infra
kubectl get pods -n cert-manager

# Verify Stage 2: config (ClusterIssuer + cluster-info + per-cluster quota)
kubectl get clusterissuer --show-labels
kubectl get cm cluster-info -n platform-infra -o yaml
kubectl get resourcequota platform-quota -n platform-infra -o yaml

# Verify Stage 3: apps (per-cluster HelmRelease podinfo)
flux get sources helm -A
flux get helmreleases -A
kubectl get all,cm -n podinfo
```

---

## 5. Using Private / Corporate Helm Sources

For internal Helm charts instead of public repositories:

### Option A: OCI Registry — GCP Artifact Registry (Recommended on GKE)
Uses GKE Workload Identity (`provider: gcp`) with zero static credentials (bind `flux-system/source-controller` KSA to a GCP SA with `roles/artifactregistry.reader`):

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: corp-charts
  namespace: my-app
spec:
  type: oci
  provider: gcp
  interval: 1h
  url: oci://europe-west9-docker.pkg.dev/<PROJECT_ID>/<REPO_NAME>
```

*(For non-GCP OCI registries like Harbor, Nexus, or Artifactory OCI, omit `provider: gcp` and add `secretRef: { name: corp-oci-creds }` with a `kubernetes.io/dockerconfigjson` Secret.)*

### Option B: Private HTTPS Helm Repo (Artifactory, Nexus, Harbor, GitLab)
Use `secretRef` for credentials and `certSecretRef` if your organization uses an internal CA:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: corp-charts
  namespace: my-app
spec:
  interval: 1h
  url: https://artifactory.corp.internal/artifactory/helm-local
  secretRef:
    name: corp-helm-auth    # Secret keys: username, password
  certSecretRef:
    name: corp-internal-ca  # Optional corporate CA (key: ca.crt)
```

### Option C: Private Git Repository Hosting a Helm Chart
Point `HelmRelease.spec.chart.spec.sourceRef` directly at a `GitRepository`:

```yaml
spec:
  chart:
    spec:
      chart: ./charts/my-app
      sourceRef:
        kind: GitRepository
        name: corp-charts-git
        namespace: my-app
```

### Corporate Best Practices
- **Never commit secrets in plaintext:** Provision auth/CA Secrets via **External Secrets Operator** (GCP Secret Manager / Vault) or encrypt with **SOPS + Cloud KMS**.
- **Private networking:** Ensure GKE VPC routing (VPN / Cloud Interconnect / Private Service Connect) and egress firewall rules allow `flux-system/source-controller` to reach the internal registry.
- **Placement:** Keep shared corporate `HelmRepository` manifests in `infra/` (or `config/`), or keep them isolated inside `clusters/<cluster>/apps/<app>/` per application.

---

## 6. Ephemeral Clusters (Delete & Rebuild to Save Costs)

Because all cluster state is declared in Git, you can delete DEV GKE clusters when not in use and recreate them identically later:

1. Recreate the GKE cluster (`auto-cluster-01` and/or `auto-cluster-02`).
2. Fetch credentials and re-run `flux bootstrap` pointing to the **same `--path`**:
   ```bash
   CLUSTER=auto-cluster-01 # or auto-cluster-02

   gcloud container clusters get-credentials ${CLUSTER} \
     --region <REGION> --project <PROJECT>

   flux bootstrap github \
     --owner=CedricElie \
     --repository=learn_fluxcd \
     --branch=main \
     --path=GKE_CONFIG_FLEET_DEV/clusters/${CLUSTER} \
     --personal
   ```
3. `flux bootstrap` is idempotent: Flux installs itself, syncs the existing `clusters/${CLUSTER}/` folder, and automatically rebuilds `infra` (`cert-manager`) → `config` (`ClusterIssuer`, quotas, namespaces) → `apps` (`podinfo` with that cluster's `values.yaml`).

### Housekeeping Notes
- **GitHub Deploy Keys:** Each re-bootstrap adds a new SSH deploy key under `GitHub Repo → Settings → Deploy keys`; clean up stale keys from deleted clusters periodically.
- **Stateful / Out-of-Band Data:** Only Git-tracked manifests are restored automatically. Stateful workloads (PersistentVolumes) or external secrets require backups or External Secrets Operator.
