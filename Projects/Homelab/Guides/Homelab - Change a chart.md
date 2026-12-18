---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Change a chart

> Change a third-party chart, one of the homelab's own charts, or the base chart of every app.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. A third-party chart
1. New version: change it under `charts:` in `gitops/versions.yaml`, or merge Renovate's pull request.
2. New settings: edit `gitops/values/<component>.yaml`. Use `{{ .site.tailnet }}` for the tailnet name.
3. Check: `make check` → passes. Then [[Homelab - Deploy a change]].

## 2. One of the homelab's charts
1. Edit `gitops/local/<chart>/`. Shared templates live in `gitops/local/lib/`.
2. Check: `make check`. Then [[Homelab - Deploy a change]].

## 3. The base chart of every app
1. In kube-charts, change `charts/app/` and bump `version` in its `Chart.yaml`. A new required `global` value also needs a test value in `charts/app/ci/*.yaml`, and in `ci-workflows/release.yml` released first.
2. Check: `make check` → every test values file renders and validates.
3. Merge to develop, then to main: CI publishes it.
4. In each app, raise `app-chart-version` in its CI and release it ([[Homelab - Release an app]]).

## If it goes wrong
- `helm lint` fails on a value: the template needs a default, or `tools/lint-values.yaml` needs the value.

## Why it works
- [[Homelab deployment]] — the gitops chart.
- [[kube-charts]] — the base chart.
