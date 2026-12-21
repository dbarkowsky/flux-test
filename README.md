# flux-test

A small sample GitOps repository for testing [Flux v2](https://fluxcd.io) deployments
against a single (training/private) Azure Kubernetes Service (AKS) cluster, following the
patterns described in:

- [GitOps with Flux](https://aks-learning.github.io/docs/deployments/gitops)
- [GitOps for Azure Kubernetes Service](https://learn.microsoft.com/en-us/azure/architecture/example-scenario/gitops-aks/gitops-blueprint-aks)

This assumes Flux is **already installed** on the cluster (e.g. via the AKS `microsoft.flux`
extension), so there's no `flux bootstrap` step — you just need to create the `GitRepository`
and `Kustomization` custom resources that tell the already-running Flux controllers where to
pull from and what to apply. Those resources live under [clusters/](clusters).

## Repository layout

```
apps/
  podinfo/
    base/                 # shared Deployment + Service (namespace-agnostic)
    overlays/
      dev/                # namespace: dylan        -- auto-deploys from `main`
      staging/            # namespace: dylan-staging -- auto-deploys from `main`, currently suspended
      production/         # namespace: dylan-prod    -- deploys only from the `production` branch
clusters/
  sources/
    git-repository-main.yaml        # GitRepository tracking `main` (used by dev + staging)
    git-repository-production.yaml  # GitRepository tracking `production` (used by production)
  dev/
    podinfo-kustomization.yaml      # Flux Kustomization -> apps/podinfo/overlays/dev
  staging/
    podinfo-kustomization.yaml      # Flux Kustomization -> apps/podinfo/overlays/staging (suspended)
  production/
    podinfo-kustomization.yaml      # Flux Kustomization -> apps/podinfo/overlays/production
```

One cluster, three environments, **three different namespaces** — `dylan`, `dylan-staging`,
`dylan-prod` — so dev/staging/production can never collide or stomp on each other even though
they all run on the same training cluster. Only `dev` (namespace `dylan`) is actually active
today; staging and production are wired up but dormant (see below).

The sample workload is [podinfo](https://github.com/stefanprodan/podinfo).

## How promotion works across the three stages

| Stage | Tracks branch | Namespace | Auto-deploys? |
|---|---|---|---|
| dev | `main` | `dylan` | Yes — every merge to `main` reconciles within ~1m |
| staging | `main` | `dylan-staging` | Wired up, but its `Kustomization` has `spec.suspend: true` — flip that to `false` (or delete the line) when you want it live. It will then auto-deploy the same way dev does. |
| production | `production` | `dylan-prod` | Only when the `production` branch moves. Flux has no built-in "approval" concept — the gate is enforced in Git: protect the `production` branch in GitHub so it only accepts changes via a reviewed, approved pull request (merge or fast-forward from `main`). Flux just keeps syncing whatever commit is on that branch. |

To promote dev → production: open a PR from `main` into `production`, get it approved, merge it.
Flux's `flux-test-production` `GitRepository` picks up the new commit and reconciles it — no
manual `kubectl apply`, ever.

## Creating the link between this repo and the cluster

Flux is already installed, so "linking" the repo is just applying the `GitRepository` +
`Kustomization` manifests once. After that, Flux's own source-controller/kustomize-controller
take over and reconcile continuously — you never run `kubectl apply` for app changes again.

```bash
# 1. Point Flux at the repo (both branches)
kubectl apply -f clusters/sources/git-repository-main.yaml
kubectl apply -f clusters/sources/git-repository-production.yaml

# 2. Tell Flux what to deploy from each branch, and where
kubectl apply -f clusters/dev/podinfo-kustomization.yaml
kubectl apply -f clusters/staging/podinfo-kustomization.yaml       # created suspended
kubectl apply -f clusters/production/podinfo-kustomization.yaml
```

If you'd rather use the Azure-native path (since Flux is installed as an AKS extension), the
equivalent is:

```bash
az k8s-configuration flux create \
  --resource-group <rg> \
  --cluster-name <cluster> \
  --cluster-type managedClusters \
  --name podinfo-dev \
  --namespace flux-system \
  --url https://github.com/dbarkowsky/flux-test \
  --branch main \
  --kustomization name=podinfo-dev path=./apps/podinfo/overlays/dev prune=true
```

Either way, these `GitRepository`/`Kustomization` files are kept in Git too (right here) so the
link itself is reproducible — if the cluster is ever rebuilt, re-applying them restores Flux's
configuration without hunting through `az` CLI history.

Set up the `production` branch and its protection rule once, from the GitHub repo settings (or
`gh`):

```bash
git branch production main
git push -u origin production
gh api repos/dbarkowsky/flux-test/branches/production/protection \
  --method PUT \
  -f required_pull_request_reviews.required_approving_review_count=1 \
  -f enforce_admins=true \
  -f restrictions=null \
  -f required_status_checks=null
```

## Validating manifests locally

```bash
kubectl kustomize apps/podinfo/overlays/dev
kubectl kustomize apps/podinfo/overlays/staging
kubectl kustomize apps/podinfo/overlays/production
```

Each should render a `Namespace`, `Service`, and `Deployment` with a different namespace name
and no overlap with the others.

## Verifying reconciliation

```bash
flux get sources git -A
flux get kustomizations -A
kubectl -n dylan get deployments,pods,svc
```

Commit a change (e.g. bump `replicas` in `apps/podinfo/overlays/dev/kustomization.yaml`), push
to `main`, and confirm Flux reconciles it within the `GitRepository`'s `interval` — no manual
`kubectl apply` required. To activate staging, edit
`clusters/staging/podinfo-kustomization.yaml`, remove/flip `suspend: true`, and
`kubectl apply` it again (or run `flux resume kustomization podinfo-staging -n flux-system`).
