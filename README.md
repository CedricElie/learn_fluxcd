# learn_fluxcd

Modular, repeatable FluxCD GitOps layout for a GKE fleet:
- Shared bases for platform **infra** (`infra/`) and **config** (`config/`)
- Shared Flux sync wiring (`fleet-sync/`) enforcing `infra → config → apps`
- Per-cluster overlays & Helm-deployed **apps** under `clusters/<cluster>/`

## Repository Structure & Folder Usage

```text
GKE_CONFIG_FLEET_DEV/
├── infra/                                # Shared fleet infra base (CRDs, namespaces, network policies)
│   ├── kustomization.yaml
│   ├── namespace.yaml
│   └── network-policy.yaml
├── config/                               # Shared fleet config base (default quotas, cluster info, namespaces)
│   ├── kustomization.yaml
│   ├── namespace.yaml
│   ├── cluster-info.yaml
│   └── resource-quota.yaml
├── fleet-sync/                           # Shared Flux Kustomization wiring (infra → config → apps)
│   ├── kustomization.yaml
│   ├── infra-ks.yaml
│   ├── config-ks.yaml
│   └── apps-ks.yaml
└── clusters/
    └── auto-cluster-01/                  # Everything specific to auto-cluster-01 lives here
        ├── kustomization.yaml            # Lists ONLY `flux-system` and `fleet.yaml` (no double-reconcile)
        ├── flux-system/                  # Managed by `flux bootstrap`
        ├── fleet.yaml                    # Entrypoint: sets CLUSTER_NAME & ENV → points to `fleet-sync/`
        ├── infra/                        # Cluster-01 infra overlay (references ../../../infra)
        │   └── kustomization.yaml
        ├── config/                       # Cluster-01 config overlay (references ../../../config)
        │   ├── kustomization.yaml
        │   └── resource-quota-patch.yaml # Cluster-01 CPU/memory quota overrides
        └── apps/                         # Cluster-01 apps (per-cluster, deployed via Helm)
            ├── kustomization.yaml
            └── podinfo/
                ├── kustomization.yaml
                ├── namespace.yaml
                ├── helm-repository.yaml  # HelmRepository source
                └── helm-release.yaml     # HelmRelease with cluster-01 Helm values
```

| Folder | Purpose | Reconciled By |
| :--- | :--- | :--- |
| `infra/` | Reusable infrastructure base manifests (platform namespaces, network policies, CRDs, operators). | Cluster overlay `clusters/<cluster>/infra/` |
| `config/` | Reusable configuration base manifests (fleet default quotas, namespaces, cluster info, RBAC). | Cluster overlay `clusters/<cluster>/config/` |
| `fleet-sync/` | Shared Flux `Kustomization` definitions (`infra-ks.yaml`, `config-ks.yaml`, `apps-ks.yaml`) that wire any cluster to its own `clusters/${CLUSTER_NAME}/{infra,config,apps}` folders in strict order. | `fleet-sync` `Kustomization` (from each cluster's `fleet.yaml`) |
| `clusters/<cluster>/` | Self-contained cluster folder. Its root `kustomization.yaml` scopes `flux-system` to only `flux-system/` and `fleet.yaml`. | `flux-system` `Kustomization` |
| `clusters/<cluster>/flux-system/` | Flux bootstrap manifests (`gotk-components.yaml`, `gotk-sync.yaml`). Managed by `flux bootstrap`. | `flux-system` `Kustomization` |
| `clusters/<cluster>/infra/` | Cluster-specific infra overlay pulling `../../../infra` + any cluster-specific infra patches/resources. | `infra` `Kustomization` (`wait: true`) |
| `clusters/<cluster>/config/` | Cluster-specific config overlay pulling `../../../config` + cluster config manifests (e.g. `resource-quota-patch.yaml`). | `config` `Kustomization` (`dependsOn: [infra]`, `wait: true`) |
| `clusters/<cluster>/apps/` | Per-cluster applications deployed via Flux Helm (`HelmRepository` + `HelmRelease`), one subfolder per app (e.g. `podinfo/`). Not shared across clusters. | `apps` `Kustomization` (`dependsOn: [config]`) |

### Reconciliation Flow

```text
GitRepository (flux-system, polls main every 1m)
  └─ Kustomization: flux-system (./GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01)
       └─ Kustomization: fleet-sync (./GKE_CONFIG_FLEET_DEV/fleet-sync)
            ├─ Kustomization: infra  (./GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/infra)  [wait: true]
            ├─ Kustomization: config (./GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/config) [dependsOn: infra, wait: true]
            └─ Kustomization: apps   (./GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/apps)   [dependsOn: config]
                 └─ HelmRelease: podinfo (HelmRepository: podinfo)
```

---

## 1. Bootstrap Flux on a Cluster

```bash
flux bootstrap github \
  --owner=CedricElie \
  --repository=learn_fluxcd \
  --branch=main \
  --path=GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01 \
  --personal
```

## 2. Validate Locally (Dry-Run)

```bash
# 1. Verify flux-system only manages flux-system + fleet-sync
flux build kustomization flux-system \
  --path ./GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01 \
  --kustomization-file ./GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/flux-system/gotk-sync.yaml \
  --dry-run | grep -A 5 -E "^kind: (GitRepository|Kustomization)$"

# 2. Verify fleet-sync renders infra, config, and apps pointing to auto-cluster-01
flux build kustomization fleet-sync \
  --path ./GKE_CONFIG_FLEET_DEV/fleet-sync \
  --kustomization-file ./GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/fleet.yaml \
  --dry-run

# 3. Verify each cluster layer builds cleanly
kubectl kustomize GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/infra
kubectl kustomize GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/config
kubectl kustomize GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/apps
```

## 3. Commit, Push, and Verify

```bash
git add -A
git commit -m "Deploy per-cluster apps via Helm under clusters/auto-cluster-01/apps"
git push origin main

# Optional: trigger immediate sync
flux reconcile source git flux-system
flux get kustomizations

# Verify infra (Stage 1)
kubectl get ns platform-infra --show-labels
kubectl get networkpolicy -n platform-infra

# Verify config (Stage 2 - cluster-01 quota overrides: 2000m CPU / 4Gi memory)
kubectl get cm cluster-info -n platform-infra -o yaml
kubectl get resourcequota platform-quota -n platform-infra -o yaml

# Verify apps (Stage 3 - HelmRelease podinfo on auto-cluster-01)
flux get sources helm -A
flux get helmreleases -A
kubectl get all -n podinfo
```

---

## Onboarding a New Cluster (e.g. `auto-cluster-02`)

1. Copy the cluster template (excluding `flux-system/` and cluster-01's apps):
   ```bash
   cp -r GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01 GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-02
   rm -rf GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-02/flux-system
   ```
2. Update `CLUSTER_NAME: auto-cluster-02` in `GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-02/fleet.yaml`.
3. Customize `auto-cluster-02/infra/`, `auto-cluster-02/config/` (e.g. `resource-quota-patch.yaml`), and `auto-cluster-02/apps/` (its own HelmReleases).
4. Commit, push to `main`, and run `flux bootstrap github` with `--path=GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-02`.
