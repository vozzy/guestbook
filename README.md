# Guestbook (Kargo demo app)

The classic Kubernetes guestbook demo, deployed with Helm on the lab estate and
promoted through Kargo. This repo owns the Helm chart, the Argo CD ApplicationSet
and the Kargo pipeline definitions. Chart values live in `platform-data`, the
AppProject in `argocd`, and estate selection in `gitops`.

## Application and chart

- App: guestbook (`guestbook-go`, the Kubernetes guestbook example), image
  `ghcr.io/akuity/guestbook` — the Kargo sample build of the classic guestbook,
  listening on port 3000. Public tags: `v0.0.1` (first promotion) and `v0.0.2`
  (left for a later promotion demo).
- Chart: `chart/` is a verbatim copy of `helm-guestbook` (version 0.1.0) from
  [argoproj/argocd-example-apps](https://github.com/argoproj/argocd-example-apps/tree/master/helm-guestbook),
  the Argo CD sample Helm chart for the classic guestbook frontend.
  Its upstream default image (`gcr.io/google-samples/gb-frontend`, port 80) has
  only tag `v5` published, so the platform-data values point the chart at the
  guestbook-go image and `containerPort: 3000`.

## Layout

```text
chart/            Helm chart (upstream helm-guestbook 0.1.0)
gitops/           Argo CD: ApplicationSet (one Application per stage) + kargo-app
kargo/            Kargo objects: Project, Warehouse, PromotionTask, Stages
```

## Stages

| Stage | Cluster | Namespace | Values (platform-data) | Deployed by |
|---|---|---|---|---|
| dev | vc2 (vCluster) | guestbook | `values/guestbook/dev/values.yaml` | Kargo promotion |
| staging | vc1 (vCluster) | guestbook | `values/guestbook/staging/values.yaml` | Kargo promotion |
| prod | cluster-01 | guestbook | `values/guestbook/prod/values.yaml` | Kargo promotion |

Argo Applications for all three stages are generated up front by the
ApplicationSet, but only dev has a values file initially. For staging and prod
`values.yaml` does not exist until Kargo's first promotion to that stage creates
it, so Argo reports a missing-values error and deploys nothing — the empty
pipeline targets. Values are plain Helm values files: any chart value may be
overridden in `values/guestbook/<stage>/values.yaml`, merged over
`values/guestbook/common.yaml`. Kargo only updates `image.tag` in that file —
in place once it exists, seeding it on the first promotion.

## Kargo pipeline

- Project `guestbook-pipeline` (namespace on cluster-01; deliberately not
  `guestbook`, which prod uses), reconciled declaratively by the
  `guestbook-pipeline` Argo Application (`gitops/kargo-app.yaml`) from `kargo/`.
- Warehouse `guestbook` watches `ghcr.io/akuity/guestbook`, constraint `^0.0`.
- Stages: `dev` requests Freight directly from the Warehouse; `staging` from
  `dev`; `prod` from `staging`.
- PromotionTask `guestbook-promote`: clone `platform-data` `main` over HTTPS →
  update/create `values/guestbook/<stage>/values.yaml` `image.tag` from the
  Freight → commit → push → `argocd-update` Application `guestbook-<stage>`.
- Applications carry `kargo.akuity.io/authorized-stage: guestbook-pipeline:<stage>`.
- Out of band: Secret in namespace `guestbook-pipeline` labelled
  `kargo.akuity.io/cred-type: git` with `repoURL` (HTTPS platform-data),
  `username` and `password` (fine-grained PAT, Contents read/write on
  `vozzy/platform-data`). Kargo's git steps use HTTPS, not SSH.

## Deployment order

1. `argocd` — AppProject destinations for vc1, cluster-01 and `guestbook-pipeline`.
2. `platform-data` — `values/guestbook/common.yaml` and `values/guestbook/dev/values.yaml`.
3. this repo — push `main`.
4. Create the Kargo git-credential Secret once the `guestbook-pipeline`
   namespace exists (after Argo syncs `gitops/kargo-app.yaml`).
5. Promote Freight `v0.0.1` in the Kargo UI: dev → staging → prod.
