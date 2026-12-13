# learn_fluxcd
basics of fluxcd

## 1. Bootstrap Flux

```bash
flux bootstrap github \
  --owner=CedricElie \
  --repository=learn_fluxcd \
  --branch=main \
  --path=GKE_CONFIG_FLEET/clusters/auto-cluster-01 \
  --personal
```

## 2. Create `kustomization.yaml` for `clusters/base`

Define a Kustomize manifest listing the base resources (such as `namespace.yaml`):

```bash
cat <<'EOF' > GKE_CONFIG_FLEET/clusters/base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
EOF
```

## 3. Add a Flux `Kustomization` to reconcile `clusters/base`

Add a Flux `Kustomization` under `GKE_CONFIG_FLEET/clusters/auto-cluster-01/` (no need to modify `flux-system/kustomization.yaml`—Flux automatically discovers manifests placed under `auto-cluster-01/`):

```bash
flux create kustomization base \
  --source=GitRepository/flux-system \
  --path="./GKE_CONFIG_FLEET/clusters/base" \
  --prune=true \
  --interval=10m \
  --export > GKE_CONFIG_FLEET/clusters/auto-cluster-01/base.yaml
```

## 4. Commit and push to `main`

```bash
git add GKE_CONFIG_FLEET/clusters/base/kustomization.yaml GKE_CONFIG_FLEET/clusters/auto-cluster-01/base.yaml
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
