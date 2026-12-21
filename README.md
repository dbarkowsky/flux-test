# flux-test

A sample GitOps repo for testing [Flux v2](https://fluxcd.io) deployments on an AKS cluster
that already has Flux installed (the `microsoft.flux` extension). The sample workload is
[podinfo](https://github.com/stefanprodan/podinfo).

Reference docs:
- [GitOps with Flux](https://aks-learning.github.io/docs/deployments/gitops)
- [GitOps for Azure Kubernetes Service](https://learn.microsoft.com/en-us/azure/architecture/example-scenario/gitops-aks/gitops-blueprint-aks)

## Quickstart — link this repo to a cluster

These are the exact commands used to get `dev` running, in order. Run all of them from a normal
terminal with the Azure CLI logged in (`az login`) and pointed at the right subscription.

```bash
# 1. Find your cluster's resource group and name
az aks list -o table

# 2. Confirm Flux is installed (look for ExtensionType microsoft.flux)
az k8s-extension list \
  --resource-group <rg> --cluster-name <cluster> --cluster-type managedClusters -o table

# 3. Create the GitRepository + Kustomization that link this repo to the cluster
az k8s-configuration flux create \
  --resource-group <rg> \
  --cluster-name <cluster> \
  --cluster-type managedClusters \
  --name podinfo-dev \
  --namespace flux-system \
  --url https://github.com/dbarkowsky/flux-test \
  --branch main \
  --interval 1m \
  --kustomization name=podinfo-dev path=./apps/podinfo/overlays/dev prune=true sync_interval=1m

# 4. Check it worked
az k8s-configuration flux show \
  --resource-group <rg> --cluster-name <cluster> \
  --cluster-type managedClusters --name podinfo-dev
```

In step 4, look for `"complianceState": "Compliant"` on both the `GitRepository` and the
`Kustomization` entries. From here on, any commit pushed to `main` is applied automatically
within ~1 minute — no `kubectl apply` required.

```bash
# 5. Try it: change something and watch it roll out
#    e.g. bump `replicas` in apps/podinfo/overlays/dev/kustomization.yaml
git commit -am "bump replicas"
git push
# wait ~1 min, then re-run step 4 and confirm sourceSyncedCommitId matches your new commit
```

### Two different "namespace" flags — don't mix them up

- `--namespace flux-system` in step 3 is where Flux's **own** `GitRepository`/`Kustomization`
  objects live. Always use `flux-system` here.
- The **app's** namespace (`dylan`) comes from the Kustomize overlay itself
  (`namespace: dylan` in [apps/podinfo/overlays/dev/kustomization.yaml](apps/podinfo/overlays/dev/kustomization.yaml)),
  not from any `az` flag.

### Gotcha: if your namespace already exists and is ARM-managed

If `dylan` (or whatever namespace you're using) was created with `az aks namespace add` (AKS
Managed Namespaces), **don't** include a `Namespace` manifest for it in your overlay — Flux
trying to also own that object gets rejected:

```
Namespace/dylan dry-run failed: admission webhook "aks-namespace-validating-webhook.azmk8s.io"
denied the request: Updating/deleting namespace dylan labels is not allowed because it is
managed by ARM.
```

That's why `apps/podinfo/overlays/dev` only sets `namespace: dylan` and has no `namespace.yaml`.
On a normal cluster (no ARM-managed namespaces), Flux *should* own namespace creation — see
`apps/podinfo/overlays/staging` for that pattern (it includes its own `namespace.yaml`).

## Repository layout

```
apps/podinfo/
  base/               # shared Deployment + Service
  overlays/
    dev/              # namespace: dylan        -- active today
    staging/          # namespace: dylan-staging -- template only, not deployed
    production/       # namespace: dylan-prod    -- template only, not deployed
clusters/             # raw GitRepository/Kustomization YAML, kept as a record of the az command above
```

Only `dev` is actually deployed right now (one `fluxConfigurations` resource, `podinfo-dev`).
`staging` and `production` are reference-only: they show how a 3-stage promotion flow would
work (staging auto-deploys from `main` but starts `suspend: true`; production tracks a separate,
branch-protected `production` branch requiring an approved PR as its deploy gate), but nothing
creates their namespaces or `fluxConfigurations` yet.

## Validating manifests locally

```bash
kubectl kustomize apps/podinfo/overlays/dev
kubectl kustomize apps/podinfo/overlays/staging
kubectl kustomize apps/podinfo/overlays/production
```
