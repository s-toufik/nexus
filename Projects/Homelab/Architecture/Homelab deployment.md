---
type: architecture
project: "[[Homelab]]"
order: 3
tags: [homelab, architecture, delivery]
updated: 2026-12-24
---

# Homelab deployment

> Git is the only way in. Branches stack up in develop, develop goes to main, and every merge to main is tagged. Argo CD follows the newest tag and turns one Helm chart into one Application per component and per app, then posts to Slack what it deployed.

Previous: [[Homelab cluster and network]] · Next: [[Homelab secrets]]

**Do it:** [[Homelab - Deploy a change]] · [[Homelab - Release an app]] · [[Homelab - Roll back]] · [[Homelab - Add an app]] · [[Homelab - Change a chart]]

## From a commit to the cluster
![[Homelab - From a commit to the cluster.excalidraw]]

| Step | Where | What happens |
|---|---|---|
| 1 | `feature/…`, `fix/…`, `docs/…` | work, branched from develop ([[Git flow]]) |
| 2 | pull request → `develop` | the Check workflow runs `make check` |
| 3 | pull request `develop` → `main` | the ruleset "Protect main" requires `Lint and validate` and `Test the tailnet policy` |
| 4 | push to `main` | the Release workflow applies the tailnet policy, tags `vX.Y.Z` and merges main back into develop |
| 5 | cluster | the root Application follows `targetRevision: "*"`, which means the newest semver tag |

The tag is the `version` in `pyproject.toml` when it is newer than the last tag. Otherwise it is the next patch ([[Semantic versioning]]).

## An app has its own path in
App repositories release themselves with the shared workflows of ci-workflows. A tag `vX.Y.Z` on their main publishes an image and a chart to GHCR (scanned, with an SBOM, provenance and a signature), then asks homelab-infra to deploy it. `vX.Y.Z-snapshot.N` on develop publishes a snapshot and deploys nothing. The chart is built from [[kube-charts]]' `app` chart and the app's `values.yml`.

```text
 app repository: tag vX.Y.Z on main ──► release workflow: image + chart on GHCR
     ──► job "Ask for the deployment": gh workflow run promote.yml (a GitHub App token)
     ──► pull request "deploy(<chart>): X.Y.Z" on main, auto-merged ──► release ──► Argo CD
 make deploy APP=<chart> VERSION=<version> ──► promote workflow ──► …   (a snapshot, or a rollback)
```

The Promote workflow:
1. It checks that the version exists on GHCR and that an app uses that chart.
2. It writes `gitops/releases/<chart>.yaml` on a branch `promote/<chart>-<version>`.
3. It opens the pull request `deploy(<chart>): <version>`, sets it to auto-merge, and closes any older one for the same chart.
4. CI passes, it merges, and the release tags it. Argo CD deploys it.

One file per chart means two deployments never conflict.

## Knowing what runs
![[Homelab - Deploy notifications, versions and restart.excalidraw]]

- **A Slack message per deployed version.** Argo CD Notifications posts to the `alerting` Slack webhook once a new revision is synced and healthy: `Deployed <app> <chart version>` for every app (label `homelab/kind=app`, trigger `on-deployed`) and `Deployed homelab-infra <tag>` for the root Application (label `homelab/kind=root`, trigger `on-released`). Each is sent once per revision (`oncePer`). Components are left out: their revision is the homelab-infra commit, so the release message covers them.
- **`make show-versions`** lists every Application with its version (a chart version, or the homelab-infra tag at its commit), sync, health and images.
- **`make restart APP="<name> …"`** restarts each Deployment, StatefulSet or DaemonSet by name, waits for it, and names any that did not come back.

## The gitops chart
`gitops/` is a [[Helm]] chart that renders only Argo CD objects ([[GitOps and Argo CD]]):

```text
gitops/values.yaml ──┬─ components:  name → namespace, wave, chart, keepOnDelete
                     ├─ apps:        name → path, role, database, kafka, client, secrets;
                     │                description, kind, calls (drawn on the portal's Map)
                     ├─ consoles:    name → namespace, service, port (UIs behind oauth2-proxy)
                     └─ podSecurity: namespace → level
gitops/versions.yaml ─── charts: repo and version · images: of the local charts
gitops/values/<c>.yaml ─ values of a third-party chart, through tpl: {{ .site.tailnet }}
gitops/local/<chart>/ ── the homelab's own charts
gitops/releases/<chart>.yaml ─ the deployed version of an app chart
          │
          ▼  templates/components.yaml · apps.yaml · projects.yaml
 AppProjects platform, apps · one Application per component · one per app
```

- **The site** (`tailnet`, `repository`, `registry`, `revision`) comes from the inventory. `make bootstrap` writes it into the root Application, and every child gets it.
- **Local charts** receive `global.site`, `global.apps`, `global.consoles`, `global.images` and `global.namespaces`, so the Keycloak, PostgreSQL, Kafka, portal and consoles charts all read the same registries.
- **App charts** receive `global.site`, `global.cluster` and `global.app`: their own entry in the registry.

## Waves and sync
Every Application syncs automatically, prunes, heals drift, applies server-side and retries forever with backoff. The `wave` annotation orders the first sync:

| Wave | What | Because |
|---|---|---|
| −50 … −25 | namespaces, monitoring CRDs, Argo CD, Tailscale operator and proxies | everything else needs them |
| −20 … −10 | External Secrets, Reloader, cert-manager, OpenBao, the secret store | secrets before their consumers |
| 0 … 5 | observability, operators, PostgreSQL, Kafka, alerting, backups | data before the apps |
| 10 … 15 | Keycloak, LLM, MCP, portal, Kafka UI, Headlamp, consoles | they need the database, Kafka, Keycloak and secrets |
| apps | every app | the platform is there |

`keepOnDelete: true` leaves out Argo CD's finalizer, so deleting an Application never deletes its data (namespaces, OpenBao, PostgreSQL, Kafka, the Tailscale pieces).

## Seeding: the one-time part
Argo CD can't install itself into an empty cluster, so `make bootstrap` seeds it once:

1. Render the seeds with `tools/render.py`: namespaces, the monitoring CRDs, Argo CD.
2. Apply the namespaces.
3. Create the Tailscale operator's OAuth Secret from the environment, if it is missing.
4. Create OpenBao's static seal key, if it is missing.
5. Apply the other seeds, then the root Application `homelab`.

From then on, Argo CD manages itself like every other component.

## Edge cases
- **A deployment pull request is a release.** Every merge to main makes a tag, so a deployment bumps the homelab-infra patch.
- **Try before releasing.** `make pin VERSION=develop` points the root Application at a branch. Don't forget `make unpin`: a pinned cluster ignores new releases.
- **No message for a pinned branch.** The `on-released` message names the tag at the root's commit, or its short commit when no tag points at it, so a pinned develop still says what it deployed.
- **The first sync is slow.** CRDs arrive with their charts, so `SkipDryRunOnMissingResource` and endless retries let later waves wait instead of failing.

## Check yourself
1. Why does Argo CD follow tags and not the main branch?
> [!success]- Answer
> A tag is a fixed, named version. You can tell exactly what runs, compare two versions, and roll back with `make pin VERSION=<tag>`. A branch moves under you. Following the newest tag still deploys every merge, because every merge to main is tagged.
2. Two apps are deployed within a minute of each other. Why don't their pull requests conflict?
> [!success]- Answer
> Each one changes only its own file, `gitops/releases/<chart>.yaml`. With one shared versions file, both would edit the same lines, and the second would need a rebase.
3. You delete the Application `postgres` by mistake. What happens to the data?
> [!success]- Answer
> Nothing. `postgres` has `keepOnDelete: true`, so its Application has no resources finalizer, and deleting it leaves the Cluster and its volume in place. The root Application recreates the Application, which adopts the existing resources.

4. An app's main gets the tag `v1.4.0`. What do you run to deploy it?
> [!success]- Answer
> Nothing. Its release workflow starts the promote workflow by itself; the deployment pull request merges itself, makes a homelab-infra release, and Slack says `Deployed <app> 1.4.0`. `make deploy` is for snapshots and rollbacks.

## Go further
- [Argo CD: sync waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/)
- [Argo CD: tracking strategies](https://argo-cd.readthedocs.io/en/stable/user-guide/tracking_strategies/)
- [Argo CD Notifications](https://argo-cd.readthedocs.io/en/stable/operator-manual/notifications/)
