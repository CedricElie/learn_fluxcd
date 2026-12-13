# learn_fluxcd
basics of fluxcd

## 1. Bootstrap Flux

```bash
flux bootstrap github \
  --owner=CedricElie \
  --repository=learn_fluxcd \
  --branch=main \
  --path=GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01 \
  --personal
```

## 2. Create `kustomization.yaml` for `clusters/base`

Define a Kustomize manifest listing the base resources (such as `namespace.yaml`):

```bash
cat <<'EOF' > GKE_CONFIG_FLEET_DEV/clusters/base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
EOF
```

## 3. Add a Flux `Kustomization` to reconcile `clusters/base`

Add a Flux `Kustomization` under `GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/` (no need to modify `flux-system/kustomization.yaml`—Flux automatically discovers manifests placed under `auto-cluster-01/`):

```bash
flux create kustomization base \
  --source=GitRepository/flux-system \
  --path="./GKE_CONFIG_FLEET_DEV/clusters/base" \
  --prune=true \
  --interval=10m \
  --export > GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/base.yaml
```

## 4. Commit and push to `main`

```bash
git add GKE_CONFIG_FLEET_DEV/clusters/base/kustomization.yaml GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/base.yaml
git commit -m "Add Flux Kustomization for clusters/base"
git push origin main
```

## 5. Verify reconciliation

Flux polls `main` every `1m0s`. You can trigger an immediate sync and verify the resources:

```bash
# Optional: trigger an immediate Git sync
flux reconcile source git flux-system

# Check Flux Kustomization status
flux get kustomizations

# Confirm the namespace from clusters/base was created
kubectl get ns ck-text1
```

## 6. Create shared fleet `infra/` and `config/` folders

Keep shared manifests outside `clusters/auto-cluster-01/` so multiple clusters in the fleet can reuse them and `flux-system` doesn't double-reconcile them:

```bash
mkdir -p GKE_CONFIG_FLEET_DEV/infra GKE_CONFIG_FLEET_DEV/config

cat <<'EOF' > GKE_CONFIG_FLEET_DEV/infra/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources: []
EOF

cat <<'EOF' > GKE_CONFIG_FLEET_DEV/config/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ck-text2
spec: {}
status: {}
EOF

cat <<'EOF' > GKE_CONFIG_FLEET_DEV/config/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
EOF
```

## 7. Add Flux `Kustomization` pointers for `infra` and `config`

Place the Flux `Kustomization` manifests under `auto-cluster-01/infra/` and `auto-cluster-01/config/` (avoid naming them `kustomization.yaml` so Flux treats them as Flux `Kustomization` resources rather than Kustomize configs). Use `--wait=true` on `infra` and `--depends-on=infra` on `config` to enforce ordering:

```bash
flux create kustomization infra \
  --source=GitRepository/flux-system \
  --path="./GKE_CONFIG_FLEET_DEV/infra" \
  --prune=true \
  --wait=true \
  --interval=10m \
  --export > GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/infra/infra-ks.yaml

flux create kustomization config \
  --source=GitRepository/flux-system \
  --path="./GKE_CONFIG_FLEET_DEV/config" \
  --depends-on=infra \
  --prune=true \
  --interval=10m \
  --export > GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/config/config-ks.yaml
```

## 8. Validate locally (dry-run)

```bash
flux build kustomization base --path ./GKE_CONFIG_FLEET_DEV/clusters/base --kustomization-file ./GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/base.yaml --dry-run
flux build kustomization infra --path ./GKE_CONFIG_FLEET_DEV/infra --kustomization-file ./GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/infra/infra-ks.yaml --dry-run
flux build kustomization config --path ./GKE_CONFIG_FLEET_DEV/config --kustomization-file ./GKE_CONFIG_FLEET_DEV/clusters/auto-cluster-01/config/config-ks.yaml --dry-run
```

## 9. Commit, push, and verify

```bash
git add GKE_CONFIG_FLEET_DEV/ README.md
git commit -m "Configure fleet layout for infra and config Kustomizations"
git push origin main

# Trigger sync and verify
flux reconcile source git flux-system
flux get kustomizations
kubectl get ns ck-text1 ck-text2
```
