---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-20
---

# Homelab - Release an app

> Ship a new version of an app: tag it in its repository, and it deploys itself. Deploy a snapshot or an older version by hand.

**Where:** the app's repository, then your Mac in homelab-infra · **All guides:** [[Homelab guides]]

## 1. Release it in its repository
1. Merge the app's develop into main with its version bumped, then tag main:
   - `git switch main && git pull && git tag vX.Y.Z && git push origin vX.Y.Z`
2. Check: `gh run list -R <owner>/<app> --workflow release.yml --limit 1` → the release workflow runs: image and chart on GHCR, then the job "Ask for the deployment".
3. Check: `helm show chart oci://ghcr.io/<owner>/charts/<chart> --version <X.Y.Z>` → prints the chart.

## 2. Watch it deploy
1. Check: `gh run list -R <owner>/homelab-infra --workflow promote.yml --limit 1` → the promote workflow started by the app's release.
2. Check: `gh pr list -R <owner>/homelab-infra --search "deploy(<chart>)"` → the pull request merges itself once CI passes, and the release tags homelab-infra.
3. Check: Slack says `Deployed <app> <X.Y.Z>`, or:
   - `make show-versions`
   - raw: `kubectl --context homelab -n argocd get applications -o json | uv run python tools/versions.py`
   → the app shows `<X.Y.Z>`, `Synced`, `Healthy`.

## 3. Deploy a snapshot or a rollback
1. Publish a snapshot from the app's develop with a tag `vX.Y.Z-snapshot.N`; it deploys nothing by itself.
2. Open the deployment pull request:
   - `make deploy APP=<chart> VERSION=<version>`
   - raw: `gh workflow run promote.yml -R <owner>/homelab-infra -f app=<chart> -f version=<version>`
3. Check as in step 2.

## If it goes wrong
- The app's release has no "Ask for the deployment" job, or it fails: the app's repository needs the GitHub App secrets `RELEASE_APP_CLIENT_ID` and `RELEASE_APP_PRIVATE_KEY` ([[Homelab - Set up GitHub]]).
- The Promote workflow fails at "Check the request": the version isn't on GHCR, or no app uses that chart.
- No Slack message: [[Homelab - Troubleshooting]].
- The app is `Degraded`: [[Homelab - Troubleshooting]].

## Why it works
- [[Homelab deployment]] — the release asks for the deployment, one file per chart, and why every deployment is a release.
