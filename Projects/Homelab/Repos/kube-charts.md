---
type: repository
project: "[[Homelab]]"
repo: https://github.com/s-toufik/kube-charts
language: Helm templates
status: active
tags: [repository, homelab]
updated: 2026-12-18
---

# kube-charts

> The `app` chart, the base of every homelab app's chart: one Deployment wired to what the app declares in the apps registry.

## Layout
| Path | What it holds |
|---|---|
| `charts/app/values.yaml` | the contract: every key and its default |
| `charts/app/values.schema.json` | the schema every app's values are checked against |
| `charts/app/templates/` | Deployment, Service, NetworkPolicy, ServiceMonitor, volumes, migrations Job, CronJobs |
| `charts/app/ci/` | test values: minimal and full |

## How it runs
- An app's release workflow pulls `app` at the version in its `app-chart-version`, renames it after the app, merges the app's `devops/helm/values.yml`, and publishes `oci://ghcr.io/<owner>/charts/<app>`.
- At deploy time, homelab-infra adds `global.site`, `global.cluster` and the app's registry entry. The chart turns them into environment variables (OpenTelemetry, OIDC, the required role, the root path) and `envFrom` the app's Secrets (`<app>-postgres`, `-kafka`, `-oidc`, `-secrets`).
- The platform's names have no default in the chart: `global.site.tailnet` and `global.cluster` are required, so a render without them fails instead of shipping a wrong name. The cluster name becomes `deployment.environment.name` in the OpenTelemetry attributes.
- The release workflow lints and renders each app's chart with test values for them (`example.ts.net`, `example`), in `ci-workflows/release.yml`.
- Every pod is non-root, read-only, without capabilities or service account token, behind a NetworkPolicy.

## How it's released
- Bump `version` in `charts/app/Chart.yaml`, run `make check`, merge to main: CI publishes the versions the registry doesn't have.
- A new required `global` value also gets a test value in `ci-workflows/release.yml`, released before any app moves to the new chart.
- Then raise `app-chart-version` in each app and release it ([[Homelab - Change a chart]]).

## Knowledge it uses
- [[Helm]], [[Deployment and StatefulSet]], [[NetworkPolicy]], [[Pod security context]], [[Jobs and CronJobs]], [[OpenTelemetry]]
