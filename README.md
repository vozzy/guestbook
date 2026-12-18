# Guestbook (Kargo demo app)

The classic Kubernetes guestbook demo, deployed with Helm on the lab estate.
This repo owns the Helm chart and the Argo CD ApplicationSet. Chart values live
in `platform-data`, the AppProject in `argocd`, and estate selection in `gitops`.

## Application and chart

- App: guestbook (`guestbook-go`, the Kubernetes guestbook example), image
  `ghcr.io/akuity/guestbook` — the Kargo sample build of the classic guestbook,
  listening on port 3000. Public tags available now: `v0.0.1` (deployed) and
  `v0.0.2` (left for a later promotion demo).
- Chart: `chart/` is a verbatim copy of `helm-guestbook` (version 0.1.0) from
  [argoproj/argocd-example-apps](https://github.com/argoproj/argocd-example-apps/tree/master/helm-guestbook),
  the Argo CD sample Helm chart for the classic guestbook frontend.
  Its upstream default image (`gcr.io/google-samples/gb-frontend`, port 80) has
  only tag `v5` published, so the platform-data values point the chart at the
  guestbook-go image and `containerPort: 3000`.
- Records/backend: not included in this first dev deployment.

## Layout

```text
chart/            Helm chart (upstream helm-guestbook 0.1.0)
gitops/           Argo CD ApplicationSet (list generator: one element per stage)
```

## Stages

| Stage | Cluster | Namespace | Values (platform-data) | Status |
|---|---|---|---|---|
| dev | vc2 (vCluster) | guestbook | `values/guestbook/dev.yaml` | enabled |
| staging | vc1 (vCluster) | guestbook | `values/guestbook/staging.yaml` | not yet |
| prod | cluster-01 | guestbook | `values/guestbook/prod.yaml` | not yet |

Only `dev` is in the generator and only `vc2` is in the `guestbook` AppProject
destinations. Adding staging/prod is: values file, generator element, project
destination. No branches: every stage is a folder-free per-stage values file on
`main` (Kargo will later commit image-tag changes into those values files).

## Deployment order

1. `argocd` — publish the `guestbook` AppProject (and `vc2` destination).
2. `platform-data` — publish `values/guestbook/dev.yaml`.
3. this repo — create `git@github.com:vozzy/guestbook.git` and push `main`.
4. `gitops` — publish `estate/guestbook.yaml`; the estate creates
   `guestbook-apps`, which creates the ApplicationSet and `guestbook-dev`.
