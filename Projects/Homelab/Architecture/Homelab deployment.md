---
type: architecture
project: "[[Homelab]]"
order: 3
tags: [homelab, architecture, delivery]
updated: 2026-12-18
---

# Homelab deployment

> Git is the only way in. Branches stack up in develop, develop goes to main, and every merge to main is tagged. Argo CD follows the newest tag and turns one Helm chart into one Application per component and per app.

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
App repositories release themselves. A tag `vX.Y.Z` on their main publishes an image and a chart to GHCR, and `vX.Y.Z-snapshot.N` on develop publishes a snapshot. The chart is built from [[kube-charts]]' `app` chart and the app's `values.yml`.

`make deploy APP=<chart> VERSION=<version>` starts the Promote workflow:
1. It checks that the version exists on GHCR and that an app uses that chart.
2. It writes `gitops/releases/<chart>.yaml` on a branch `promote/<chart>-<version>`.
3. It opens the pull request `deploy(<chart>): <version>`, sets it to auto-merge, and closes any older one for the same chart.
4. CI passes, it merges, and the release tags it. Argo CD deploys it.

One file per chart means two deployments never conflict.

## The gitops chart
`gitops/` is a [[Helm]] chart that renders only Argo CD objects ([[GitOps and Argo CD]]):

```text
gitops/values.yaml ──┬─ components:  name → namespace, wave, chart, keepOnDelete
                     ├─ apps:        name → path, role, database, kafka, client, secrets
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
- **Local charts** receive `global.site`, `global.apps`, `global.images` and `global.namespaces`, so the Keycloak, PostgreSQL, Kafka and portal charts all read the same apps registry.
- **App charts** receive `global.site`, `global.cluster` and `global.app`: their own entry in the registry.

## Waves and sync
Every Application syncs automatically, prunes, heals drift, applies server-side and retries forever with backoff. The `wave` annotation orders the first sync:

| Wave | What | Because |
|---|---|---|
| −50 … −25 | namespaces, monitoring CRDs, Argo CD, Tailscale operator and proxies | everything else needs them |
| −20 … −10 | External Secrets, Reloader, cert-manager, OpenBao, the secret store | secrets before their consumers |
| 0 … 5 | observability, operators, PostgreSQL, Kafka, alerting, backups | data before the apps |
| 10 … 15 | Keycloak, LLM, MCP, portal | they need the database and secrets |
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

## Go further
- [Argo CD: sync waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/)
- [Argo CD: tracking strategies](https://argo-cd.readthedocs.io/en/stable/user-guide/tracking_strategies/)
