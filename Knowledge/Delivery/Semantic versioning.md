---
type: concept
domain: Delivery
level: beginner
tags: [concept, delivery]
updated: 2026-12-18
---

# Semantic versioning

> `MAJOR.MINOR.PATCH`: bump PATCH for fixes, MINOR for new backwards-compatible features, MAJOR for breaking changes. A version number becomes a promise about what upgrading will do.

## Why it matters
A version is how you say *exactly* what runs, roll back to a known state, and decide how careful an upgrade must be. Mutable versions ("latest", re-tagging) break all three.

## How it works
- `1.4.2 → 1.4.3`: safe fix. `→ 1.5.0`: new things, old ones still work. `→ 2.0.0`: read the changelog.
- `0.x.y`: anything may change — early development.
- Pre-releases: `1.5.0-rc.1`. Build metadata: `+k3s1` (k3s' `v1.36.5+k3s1`).
- A **git tag** `vX.Y.Z` marks the commit; CI builds artefacts from it. Tags must be **immutable**: once published, never move them.

## In our projects
- App release = tag `vX.Y.Z` on `main` → image and chart `X.Y.Z`; a snapshot `vX.Y.Z-snapshot.N` on `develop` → `X.Y.Z-snapshot.N`, a SemVer pre-release that sorts before `X.Y.Z` ([[Homelab deployment]]).
- `gitops/releases/<chart>.yaml` holds the deployed version of one app; `gitops/versions.yaml` the versions of the third-party charts, kept current by Renovate.
- homelab-infra is tagged on every merge to `main`: the version in `pyproject.toml` when it's newer than the last tag, else the next patch. Argo CD follows the newest tag.
- kube-charts bumps a chart's `version` in `Chart.yaml` to publish it.

## Pitfalls we met
- Re-tagging a version after a fix leaves caches holding the old content under the same name; tagging the next patch takes one command.

## Check yourself
1. You add an optional field to an API response. Which part do you bump? You rename an endpoint?
> [!success]- Answer
> An optional field is a backwards-compatible addition: MINOR. Renaming an endpoint breaks every client that calls the old name: MAJOR (or keep the old name working too, and it's MINOR).
2. Why must a published tag never move?
> [!success]- Answer
> Everyone who used it believes it names one commit and one image. Moved, caches and servers keep the old content under the same name, nobody can tell which code runs, and rolling back to it no longer means going back to what was there.

## Go further
- [semver.org](https://semver.org/).
- [Keep a Changelog](https://keepachangelog.com/).
