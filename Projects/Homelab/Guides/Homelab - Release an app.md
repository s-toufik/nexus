---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Release an app

> Ship a new version of an app: tag it in its repository, then deploy it.

**Where:** the app's repository, then your Mac in homelab-infra · **All guides:** [[Homelab guides]]

## 1. Release it in its repository
1. Merge the app's develop into main with its version bumped. Its CI tags `vX.Y.Z` and publishes the image and the chart to GHCR.
2. Check: `helm show chart oci://ghcr.io/<owner>/charts/<chart> --version <X.Y.Z>` → prints the chart.

## 2. Deploy it
1. Open the deployment pull request:
   - `make deploy APP=<chart> VERSION=<X.Y.Z>`
   - raw: `gh workflow run promote.yml -R <owner>/homelab-infra -f app=<chart> -f version=<X.Y.Z>`
2. Check: `gh pr list -R <owner>/homelab-infra --search "deploy(<chart>)"` → the pull request merges itself once CI passes.
3. Check: `kubectl --context homelab -n argocd get application <app>` → `Synced`, `Healthy` a minute after the release.

A snapshot deploys the same way with `VERSION=<X.Y.Z-snapshot.N>`.

## If it goes wrong
- The Promote workflow fails at "Check the request": the version isn't on GHCR, or no app uses that chart.
- The app is `Degraded`: [[Homelab - Troubleshooting]].

## Why it works
- [[Homelab deployment]] — one file per chart, and why every deployment is a release.
