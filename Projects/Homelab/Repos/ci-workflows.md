---
type: repository
project: "[[Homelab]]"
repo: https://github.com/<owner>/ci-workflows
language: GitHub Actions YAML
status: active
tags: [repository, homelab, delivery]
updated: 2026-12-20
---

# ci-workflows

> The GitHub Actions workflows every homelab repository calls, and their shared Renovate preset. A repository keeps a short `ci.yml` that calls them at `@v1`, so how projects are checked, released and deployed changes in one place.

```text
 push or pull request ──► python.yml / node.yml ──► format, lint, import contracts, types, tests; build the image

 tag vX.Y.Z-snapshot.N on develop ─┐
 tag vX.Y.Z on main ───────────────┴─► version.yml ──► release.yml
                     image ◄── build, Trivy scan, SBOM, provenance, cosign
                     chart ◄── kube-charts' app chart + the app's devops/helm/values.yml
                     release only ──► promote.yml in homelab-infra ──► Argo CD deploys it
```

## Layout
| Workflow | Does |
|---|---|
| `python.yml` | `uv sync`, `ruff format --check`, `ruff check`, `lint-imports .importlinter`, `ty check`, `pytest`; builds the image without pushing it |
| `node.yml` | `npm ci`, format, lint, typecheck, tests; builds the image |
| `version.yml` | reads the tag, checks it is on its branch (`main` for a release, `develop` for a snapshot), gives the channel and version |
| `release.yml` | image and chart, scanned, published and signed; for a release, asks homelab-infra to deploy it with a GitHub App token |
| `python-library.yml` | builds a library's package (a snapshot as `X.Y.Z.devN`) for its caller to publish |
| `check.yml` | `actionlint`; on a `vX.Y.Z` tag of main, moves the major tag `vX` |

## How it's used
- An app's `ci.yml` calls `python.yml` or `node.yml` on every push, and `release.yml` on a tag, with `app-chart-version` and the secrets `RELEASE_APP_CLIENT_ID` and `RELEASE_APP_PRIVATE_KEY` ([[Homelab - Set up GitHub]]).
- What a tag publishes and deploys: [[Homelab deployment]] and [[Homelab - Release an app]].

## How it's released
A change merges to main and gets a `vX.Y.Z` tag; `check.yml` moves `v1` to it, so every repository picks it up at its next run. A breaking change gets `v2`, and repositories move to it one by one.

## Knowledge it uses
- [[CI with GitHub Actions]], [[Container image]], [[Git flow]], [[Semantic versioning]]
