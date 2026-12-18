---
type: guide
project: "[[Agent runtime]]"
tags: [guide, agent-runtime]
updated: 2026-12-18
---

# Agent runtime - Release a version

> From `develop` to a tag to the homelab: what CI publishes for each tag, and how a version reaches the cluster.

**Where:** on your Mac and GitHub; homelab-infra deploys it · **All guides:** [[Agent runtime guides]]

## Build the image

`make image` builds `agent-runtime:local`. The image listens on port 8000, reads its configuration from `/app/config`, and takes the [[Agent runtime - Configure it]] above.

On the homelab every agent runs from the same chart, built from [[kube-charts]]' `app` chart and `devops/helm/values.yml` (port, env variables, the migrations command, resources). homelab-infra's apps registry adds what differs per agent: `AGENT=<name>`, its route `/api/agents/<name>`, its role, its database and its Keycloak client ([[Homelab LLM and agent]]).

## What each tag publishes

```text
 feature/…  ──PR──►  develop  ──PR──►  main
                        │                  │
                        └─ tag             └─ tag vX.Y.Z                     a release
                           vX.Y.Z-snapshot.N  image ghcr.io/<owner>/agent-runtime:X.Y.Z
                           image and chart    chart oci://ghcr.io/<owner>/charts/agent-runtime:X.Y.Z
                           X.Y.Z-snapshot.N   then asks homelab-infra to deploy it
                           (deployed only
                           if you ask)
```

| Event | CI (`.github/workflows/ci.yml`, calling the shared `ci-workflows`) | Publishes | On the homelab |
|---|---|---|---|
| Pull request or push to `develop` or `main` | `check`: every check `make check` runs | nothing | nothing changes |
| Tag `vX.Y.Z-snapshot.N` on `develop` | `check`, then `release` | image and chart `X.Y.Z-snapshot.N`, scanned and signed | nothing, until `make deploy … VERSION=X.Y.Z-snapshot.N` |
| Tag `vX.Y.Z` on `main` | `check`, then `release` | image and chart `X.Y.Z`, scanned and signed | the promote workflow opens `deploy(agent-runtime): X.Y.Z` in homelab-infra; it merges itself when CI passes |

- The `version` job refuses a tag on the wrong branch, or whose `X.Y.Z` differs from the version in the project's manifest, and then nothing is published ([[Git flow]]).
- The chart is kube-charts' `app` chart at the version `ci.yml` names (`app-chart-version`), with `devops/helm/values.yml` baked in ([[kube-charts]]).

## What is deployed

The homelab runs the version in homelab-infra's `gitops/releases/agent-runtime.yaml`: every `agent-<name>` uses that chart, so one deployment updates them all. From the Mac:

```bash
kubectl --context homelab -n argocd get applications -o custom-columns='NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status' | grep -E 'NAME|agent'
kubectl --context homelab -n apps get deploy -o custom-columns='NAME:.metadata.name,IMAGE:.spec.template.spec.containers[0].image'
```

## Release a version

1. Bump the version in the project's manifest on `develop`, merge `develop` into `main` (pull request); CI is green.
2. Tag `main`:
   ```bash
   git switch main && git pull
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```
3. **Actions**: `release` is green: image, chart and the deployment request.
4. In homelab-infra, the pull request `deploy(agent-runtime): X.Y.Z` merges itself, and the release tags homelab-infra:
   ```bash
   gh pr list -R <owner>/homelab-infra --search "deploy(agent-runtime)"
   ```
5. Argo CD syncs it: the migrations Job runs first, then the new pods. Check with the commands above.

To deploy a snapshot, or to deploy again by hand: `make deploy APP=agent-runtime VERSION=<X.Y.Z or X.Y.Z-snapshot.N>` in homelab-infra (raw: `gh workflow run promote.yml -R <owner>/homelab-infra -f app=agent-runtime -f version=<version>`).

Roll back: deploy the previous version the same way. The step-by-step version: [[Homelab - Release an app]] and [[Homelab - Roll back]].

It is served by [Granian](https://github.com/emmett-framework/granian), configured with `GRANIAN_*` variables in `devops/docker/Dockerfile`. Set any other Granian option the same way in your deployment, without rebuilding:

| Variable | Effect |
|---|---|
| `GRANIAN_WORKERS=2` | Two worker processes, each with its own app and container |
| `GRANIAN_WORKERS_MAX_RSS=1024` | Restarts a worker that grows above 1 GiB |

Granian's own start and stop lines keep Granian's format; everything the worker logs uses the service's format.

---

## If it goes wrong
- [[Homelab - Troubleshooting]] · undo: [[Homelab - Roll back]].

## Why it works
- [[Git flow]] · [[Homelab deployment]] · [[Semantic versioning]]
