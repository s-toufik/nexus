---
type: guide
project: "[[Homelab UI]]"
tags: [guide, homelab-ui]
updated: 2026-12-18
---

# Homelab UI - Release a version

> Tag a version, let CI publish the image and chart, and let homelab-infra deploy it.

**Where:** on your Mac and GitHub; Argo CD deploys · **All guides:** [[Homelab UI guides]]

The homelab runs homelab-ui from its own chart, `oci://ghcr.io/<owner>/charts/homelab-ui` (kube-charts' `app` chart with `devops/helm/values.yml` built in), and the image `ghcr.io/<owner>/homelab-ui`, both at the version of a git tag.

1. Bump `version` in `package.json` on `develop`, `make check`, merge `develop` into `main`.
2. Tag `main`:
   ```bash
   git switch main && git pull
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```
3. **Actions**: `check`, then `release` are green: image, chart, and the deployment request.
4. In homelab-infra, the pull request `deploy(homelab-ui): X.Y.Z` merges itself; Argo CD syncs it:
   ```bash
   gh pr list -R <owner>/homelab-infra --search "deploy(homelab-ui)"
   ```
5. Open `https://homelab.<tailnet>` and reload.

A tag `vX.Y.Z-snapshot.N` on `develop` publishes a snapshot without deploying it; deploy one with `make deploy APP=homelab-ui VERSION=X.Y.Z-snapshot.N` in homelab-infra (raw: `gh workflow run promote.yml -R <owner>/homelab-infra -f app=homelab-ui -f version=X.Y.Z-snapshot.N`), and the same way back to the release ([[Homelab - Release an app]]).

Ports, probes, resources and env variables are in `devops/helm/values.yml`; the next release carries a change there to the homelab.

## If it goes wrong
- Old UI still served after a deploy: reload without the cache (Cmd+Shift+R); `index.html` is never cached, so a second reload is enough.
- Undo: [[Homelab - Roll back]].

## Why it works
- [[Homelab UI delivery]] — the image, the chart, multi-platform builds.
- [[Homelab deployment]] · [[Semantic versioning]] · [[Git flow]]
