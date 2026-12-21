# flux-test

A small sample GitOps repository for testing [Flux v2](https://fluxcd.io) deployments
against a single (training/private) Azure Kubernetes Service (AKS) cluster, following the
patterns described in:

- [GitOps with Flux](https://aks-learning.github.io/docs/deployments/gitops)
- [GitOps for Azure Kubernetes Service](https://learn.microsoft.com/en-us/azure/architecture/example-scenario/gitops-aks/gitops-blueprint-aks)

This assumes Flux is **already installed** on the cluster (via the AKS `microsoft.flux`
extension), so there's no `flux bootstrap` step — you just need to create the `GitRepository`
and `Kustomization` custom resources that tell the already-running Flux controllers where to
pull from and what to apply. Those resources live under [clusters/](clusters).

## Repository layout

```
apps/
  podinfo/
    base/                 # shared Deployment + Service (namespace-agnostic)
    overlays/
      dev/                # namespace: dylan        -- active today, auto-deploys from `main`
      staging/            # namespace: dylan-staging -- template only, not deployed (see below)
      production/         # namespace: dylan-prod    -- template only, not deployed (see below)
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

Only **dev** (namespace `dylan`) is actually applied to the cluster right now, via one
`fluxConfigurations` object named `podinfo-dev`. Staging and production are kept here as
reference templates for a 3-stage promotion flow, but nothing creates their namespaces or
applies their `Kustomization` CRs yet — see [Current status](#current-status) below.

The sample workload is [podinfo](https://github.com/stefanprodan/podinfo).

## A note on namespace ownership (important — read this before copying this repo)

This cluster is a **shared training cluster** that uses [AKS Managed Namespaces](https://learn.microsoft.com/en-us/azure/aks/managed-namespaces)
(`Microsoft.ContainerService/managedClusters/managedNamespaces`) — each person gets one
ARM-provisioned namespace (`dylan`, `kaegan`, `darian`, `claudio`, ...) with its own quota and
network policy, created via `az aks namespace add`, not via `kubectl`/GitOps.

Because of that, **`apps/podinfo/overlays/dev` deliberately does not include a `Namespace`
manifest.** `dylan` already exists and is tracked by ARM; if Flux also tried to apply a
`Namespace/dylan` object, the cluster's admission webhook rejects it:

```
Namespace/dylan dry-run failed: admission webhook "aks-namespace-validating-webhook.azmk8s.io"
denied the request: Updating/deleting namespace dylan labels is not allowed because it is
managed by ARM. Please update this namespace through ARM api.
```

So dev's `kustomization.yaml` only sets `namespace: dylan` (which rewrites `metadata.namespace`
on the Deployment/Service) and never creates the namespace itself.

**In a typical project without ARM-managed namespaces, Flux *should* own namespace creation** —
that's the standard, fully-reproducible GitOps pattern, and it's what `staging/` and
`production/` still demonstrate here as a reference:

```yaml
# apps/podinfo/overlays/staging/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dylan-staging
```

```yaml
# apps/podinfo/overlays/staging/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: dylan-staging
resources:
  - ../../base
  - namespace.yaml   # <- Flux creates and manages the namespace itself
```

If you ever point this repo at a normal (non-managed-namespace) cluster, add a `namespace.yaml`
back into `apps/podinfo/overlays/dev` and reference it the same way.

## Current status

Only `podinfo-dev` exists as a real Azure resource today:

```bash
az k8s-configuration flux show \
  --resource-group aks-deployment-zone --cluster-name azurite \
  --cluster-type managedClusters --name podinfo-dev
```

`staging` and `production` are **not** created in Azure — their files exist purely so the
promotion flow (see below) is documented and ready to use once you decide to provision
`dylan-staging`/`dylan-prod` namespaces (or point them at a non-managed-namespace cluster).

## How promotion would work across the three stages (once staging/production are enabled)

| Stage | Tracks branch | Namespace | Auto-deploys? |
|---|---|---|---|
| dev | `main` | `dylan` | Yes — every merge to `main` reconciles within ~1m. **Active today.** |
| staging | `main` | `dylan-staging` | Template only. Its `Kustomization` has `spec.suspend: true`; flip that to `false` once applied. |
| production | `production` | `dylan-prod` | Template only. Flux has no built-in "approval" concept — the gate is enforced in Git: protect the `production` branch in GitHub so it only accepts changes via a reviewed, approved pull request. Flux just keeps syncing whatever commit is on that branch. |

## Creating the link between this repo and the cluster

Flux is already installed, so "linking" the repo is just creating the `GitRepository` +
`Kustomization` objects once. After that, Flux's own source-controller/kustomize-controller
take over and reconcile continuously — you never run `kubectl apply` for app changes again.

This repo includes the raw CR manifests under [clusters/](clusters) as the reproducible record
of that link, but on this cluster the link was actually created via the Azure-native path (since
Flux runs as an AKS extension here). Two different "namespace" concepts matter:

- `--namespace` on `az k8s-configuration flux create` is where **Flux's own `GitRepository`/
  `Kustomization` CR objects** live (its bookkeeping namespace) — use `flux-system`, the Flux
  convention. It is **not** where the app gets deployed.
- The app's namespace comes entirely from the Kustomize overlay (`namespace: dylan` in
  `apps/podinfo/overlays/dev/kustomization.yaml`).

```bash
az k8s-configuration flux create \
  --resource-group aks-deployment-zone \
  --cluster-name azurite \
  --cluster-type managedClusters \
  --name podinfo-dev \
  --namespace flux-system \
  --url https://github.com/dbarkowsky/flux-test \
  --branch main \
  --interval 1m \
  --kustomization name=podinfo-dev path=./apps/podinfo/overlays/dev prune=true sync_interval=1m
```

(`--interval`/`sync_interval` default to 600s; set them to `1m` for fast feedback while testing, per
the [GitOps with Flux](https://aks-learning.github.io/docs/deployments/gitops) guidance to avoid a
slow polling interval.)

If you'd rather apply the raw CRDs directly with `kubectl` (e.g. on a cluster without the Azure
extension wrapper), the equivalent is:

```bash
kubectl apply -f clusters/sources/git-repository-main.yaml
kubectl apply -f clusters/dev/podinfo-kustomization.yaml
```

Either way, keep these files in Git too, so the link itself is reproducible — if the cluster is
ever rebuilt, re-applying them (or re-running the `az` command) restores Flux's configuration
without hunting through `az` CLI history.

When you're ready to enable production's manual-approval gate, set up the `production` branch
and its protection rule once from the GitHub repo settings (or `gh`):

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

`dev` renders only a `Service` + `Deployment` (namespace `dylan`, pre-existing). `staging` and
`production` additionally render their own `Namespace` object, per the pattern above.

## Verifying reconciliation

```bash
az k8s-configuration flux show \
  --resource-group aks-deployment-zone --cluster-name azurite \
  --cluster-type managedClusters --name podinfo-dev
```

Look for `"complianceState": "Compliant"` on both the `GitRepository` and `Kustomization`
entries in `statuses`. Commit a change (e.g. bump `replicas` in
`apps/podinfo/overlays/dev/kustomization.yaml`), push to `main`, and re-check after the sync
interval (default 600s) — no manual `kubectl apply` required.
