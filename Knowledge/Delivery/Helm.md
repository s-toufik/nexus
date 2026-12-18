---
type: concept
domain: Delivery
level: beginner
tags: [concept, delivery, kubernetes]
updated: 2026-12-18
---

# Helm

> The package manager for Kubernetes. A **chart** is a folder of templated Kubernetes manifests plus default **values**; installing it with your values creates a **release**, which Helm can upgrade, inspect and roll back.

## Why it matters
Raw YAML doesn't scale: the same 200 lines repeated per service, with a few values changed. Helm turns that into one template and many small values files, and tracks every install as a numbered revision you can return to.

## How it works
- **Chart**: `Chart.yaml` (name, version, appVersion), `values.yaml` (defaults), `templates/*.yaml` (Go templates + [Sprig](https://masterminds.github.io/sprig/) functions), optional `values.schema.json`.
- **Render**: values (defaults ← your files ← `--set`) are merged, templates rendered into manifests, sent to the API.
- **Release**: an installed chart with a name and a namespace; each upgrade is a **revision** stored as a Secret in the namespace. `helm history`, `helm rollback <rel> <rev>`.
- **Hooks**: Jobs annotated `helm.sh/hook: post-install,post-upgrade` run at those moments ([[Jobs and CronJobs]]).
- **Library charts** hold shared templates (`define`/`include`), never installed alone.
- **OCI registries**: `helm install x oci://ghcr.io/s-toufik/charts/app --version 0.3.0`.
- **helm-diff** plugin: shows what an upgrade would change.

## In our projects
- kube-charts holds `app`, the base chart every app is built on ([[kube-charts]]).
- Each app's release publishes a chart named after it: `app` at the version the app's CI names, plus the app's `devops/helm/values.yml` baked in, to `oci://ghcr.io/<owner>/charts`.
- homelab-infra's `gitops/` is itself a Helm chart that renders only Argo CD objects; its `local/` charts (`postgres`, `kafka`, `keycloak`, `portal`…) are the homelab's own ([[Homelab deployment]]).
- You don't run `helm install` or `helm upgrade`: [[GitOps and Argo CD|Argo CD]] renders every chart and applies the result. `make render` renders them all locally, as CI does.

## Pitfalls we met
- Argo CD renders with `helm template`, so there are no Helm releases in the cluster: `helm list` shows nothing, and a rollback is a git change ([[Homelab - Roll back]]).
- Templates with `{{ }}` in data (Grafana dashboards) must not be re-rendered: the chart's `configFiles.template` is off by default.
- A values typo is silently ignored without a schema — `values.schema.json` makes it an error.

## Check yourself
1. What's the difference between a chart's `version` and `appVersion`?
> [!success]- Answer
> `version` is the chart's own version: it changes when the templates or defaults change. `appVersion` is the version of the application the chart deploys, usually the image tag. They move independently.
2. Helm keeps a release's history in the cluster. Why is there none in the homelab, and where is the history instead?
> [!success]- Answer
> Argo CD only uses Helm to render manifests, then applies them itself, so no Helm release exists. The history is git: every version of every value is a commit, every deployment a tag, and rolling back means deploying an older version or tag.

## Go further
- [Using Helm](https://helm.sh/docs/intro/using_helm/), [Charts](https://helm.sh/docs/topics/charts/), [Chart template guide](https://helm.sh/docs/chart_template_guide/).
- [Chart hooks](https://helm.sh/docs/topics/charts_hooks/).
- [helm-diff](https://github.com/databus23/helm-diff).
