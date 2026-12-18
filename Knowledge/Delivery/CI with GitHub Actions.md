---
type: concept
domain: Delivery
level: beginner
tags: [concept, delivery, ci]
updated: 2026-12-18
---

# CI with GitHub Actions

> Continuous integration: every push runs checks and builds automatically; a release tag publishes artefacts. GitHub Actions runs **workflows** (YAML in `.github/workflows/`) of **jobs** and **steps** on GitHub's machines.

## Why it matters
A build on your laptop depends on your laptop. CI builds from the repository alone, the same way every time, and leaves a log of what was published from which commit — the base of trust in a release.

## How it works
- **Triggers** (`on:`): `push` to branches, tags (`v*`), pull requests, schedules, manual.
- **Jobs** run on runners (`ubuntu-latest`), each a list of **steps**: `uses:` an action (`actions/checkout`, `docker/build-push-action`) or `run:` a shell command.
- **Secrets** (registry tokens) are injected as env variables, masked in logs; `GITHUB_TOKEN` can push to GHCR.
- **Reusable workflows** (`workflow_call`): one workflow called by many repositories.

## In our projects
- Every app's `ci.yml` is a few lines that call the shared workflows of the `ci-workflows` repository: `python.yml` or `node.yml` checks every push and pull request; `release.yml` runs on a tag.
- `release.yml`: the `version` job matches the tag to its branch and to the declared version (`vX.Y.Z` on `main`, `vX.Y.Z-snapshot.N` on `develop`); then it builds, scans (Trivy), publishes and signs (cosign) the image on GHCR, builds the chart from kube-charts' `app` chart and signs it too. A release then starts homelab-infra's `promote` workflow, which opens the deployment pull request ([[Homelab deployment]]).
- homelab-infra: `check` runs `make check` on every pull request; `release` applies the tailnet policy and tags `main`; `promote` writes `gitops/releases/<chart>.yaml`.
- kube-charts: `charts.yml` lints and renders every chart on every push; publishes new chart versions on `main` ([[kube-charts]]).

## Pitfalls we met
- A chart not found by `make deploy`: the tag's workflow failed, or it never ran because the tag doesn't match the declared version.
- The release asks another repository to act, so it needs a GitHub App token (`RELEASE_APP_CLIENT_ID`, `RELEASE_APP_PRIVATE_KEY`), not the workflow's own token.

## Check yourself
1. What does a reusable workflow give you over copying the same YAML into three repositories?
> [!success]- Answer
> One copy to fix and improve: a change lands in every repository at once, they can't drift apart, and each app's workflow stays a few lines that pass only what differs.
2. Where would you look to know which commit an image `1.1.3` was built from?
> [!success]- Answer
> The git tag `v1.1.3`: `git rev-list -n 1 v1.1.3` gives the commit, and the Actions run that tag triggered shows the same commit and its build log. The image's cosign signature also records the workflow and commit that built it.

## Go further
- [GitHub Actions docs](https://docs.github.com/en/actions).
- [Reusing workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows).
