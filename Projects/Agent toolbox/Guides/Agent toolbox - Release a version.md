---
type: guide
project: "[[Agent toolbox]]"
tags: [guide, agent-toolbox]
updated: 2026-12-18
---

# Agent toolbox - Release a version

> From `develop` to a tag to the homelab.

**Where:** on your Mac and GitHub; Argo CD deploys · **All guides:** [[Agent toolbox guides]]

## Build the image

`make docker_build` builds `agent-toolbox:local`. It listens on port 8001; set the environment variables above on the container, with `TOOLBOX_URL` matching the address clients use.

On the homelab it runs from its own chart, built on kube-charts' `app` chart with `devops/helm/values.yml` baked in (environment, port, the working-directory volume, resources). homelab-infra adds only its entry in the apps registry of `gitops/values.yaml`: its path `/api/toolbox` and the role `tool:use` ([[Homelab - Add an app]]).

## What each tag publishes

```text
 feature/…  ──PR──►  develop  ──PR──►  main
                        │                  │
                        └─ tag             └─ tag vX.Y.Z                     a release
                           vX.Y.Z-snapshot.N  image ghcr.io/<owner>/agent-toolbox:X.Y.Z
                           image and chart    chart oci://ghcr.io/<owner>/charts/agent-toolbox:X.Y.Z
                           X.Y.Z-snapshot.N   then asks homelab-infra to deploy it
                           (deployed only
                           if you ask)
```

| Event | CI (`.github/workflows/ci.yml`, calling the shared `ci-workflows`) | Publishes | On the homelab |
|---|---|---|---|
| Pull request or push to `develop` or `main` | `check`: every check `make check` runs | nothing | nothing changes |
| Tag `vX.Y.Z-snapshot.N` on `develop` | `check`, then `release` | image and chart `X.Y.Z-snapshot.N`, scanned and signed | nothing, until `make deploy … VERSION=X.Y.Z-snapshot.N` |
| Tag `vX.Y.Z` on `main` | `check`, then `release` | image and chart `X.Y.Z`, scanned and signed | the promote workflow opens `deploy(agent-toolbox): X.Y.Z` in homelab-infra; it merges itself when CI passes |

- The `version` job refuses a tag on the wrong branch, or whose `X.Y.Z` differs from the version in the project's manifest, and then nothing is published ([[Git flow]]).
- The chart is kube-charts' `app` chart at the version `ci.yml` names (`app-chart-version`), with `devops/helm/values.yml` baked in ([[kube-charts]]).

## What is deployed

The homelab runs the version in homelab-infra's `gitops/releases/agent-toolbox.yaml`. From the Mac:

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
4. In homelab-infra, the pull request `deploy(agent-toolbox): X.Y.Z` merges itself, and the release tags homelab-infra:
   ```bash
   gh pr list -R <owner>/homelab-infra --search "deploy(agent-toolbox)"
   ```
5. Argo CD syncs it: the migrations Job runs first when the app has one, then the new pods. Check with the commands above.

To deploy a snapshot, or to deploy again by hand: `make deploy APP=agent-toolbox VERSION=<X.Y.Z or X.Y.Z-snapshot.N>` in homelab-infra (raw: `gh workflow run promote.yml -R <owner>/homelab-infra -f app=agent-toolbox -f version=<version>`).

Roll back: deploy the previous version the same way. The step-by-step version: [[Homelab - Release an app]] and [[Homelab - Roll back]].

The image is served by [Granian](https://github.com/emmett-framework/granian), configured with `GRANIAN_*` variables in the Dockerfile (ASGI interface, factory, host, port, access log). Set any other Granian option the same way in your deployment, without rebuilding: for example `GRANIAN_WORKERS=2` for two worker processes (each one builds its own server and tools), or `GRANIAN_WORKERS_MAX_RSS=1024` to restart a worker that grows above 1 GiB — useful here, since `python_executor` runs user code.

## If it goes wrong
- Undo: [[Homelab - Roll back]].

## Why it works
- [[Git flow]] · [[Homelab deployment]] · [[Semantic versioning]]
