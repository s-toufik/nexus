---
type: path
track: Platform
time: ~8 h
projects: ["[[Homelab]]", "[[Homelab UI]]", "[[Agent runtime]]"]
tags: [path]
updated: 2026-12-18
---

# Path - Shipping changes

> **Goal:** change anything on the homelab safely — know which file owns a setting, check, try, release, prove, undo — and release an app version end to end.
> **Time:** ~8 h.
> **Before:** [[Path - Containers and Kubernetes]]. **Then:** [[Path - The front door]] · [[Path - Data]] · [[Path - Seeing inside]]. **All paths:** [[Paths]]

## Principles → projects
| Principle | Where it lives in our projects |
|---|---|
| Templated packages | kube-charts' `app` chart; each app's chart is built from it with the app's `values.yml` |
| Git is the only way in | Argo CD follows the newest `v*` tag of homelab-infra ([[GitOps and Argo CD]]) |
| One chart lists everything | `gitops/` renders one Argo CD Application per component and per app |
| Settings in layers | chart defaults → the app's `devops/helm/values.yml` → the registry's `values:` and `global` |
| Check before merging | `make check`: lint, render, validate the manifests, test the tailnet policy |
| One version = image + chart | a tag `vX.Y.Z` in every app repository; `make deploy` |

## Warm-up (optional, from the paths before)
1. Why does changing a ConfigMap or Secret an app reads restart its pods?
> [!success]- Answer
> The app chart annotates every Deployment with `reloader.stakater.com/auto: "true"`. Reloader watches what the pods use and rolls the Deployment when it changes.

## 1. Charts and values · ~2 h

### Learn
**Definitions**
- **Chart** — a folder of templated manifests (`templates/`), defaults (`values.yaml`), metadata (`Chart.yaml`: `version` of the chart, `appVersion` of the software) ([[Helm]]).
- **Rendering** — values merged (defaults ← your files ← overrides), templates filled with Go templates ([[YAML and templating]]).
- **`required`** — a template function that stops rendering with a message when a value is empty.
- **values.schema.json** — a JSON Schema for values: with `additionalProperties: false`, a typo fails instead of being ignored.

**How it works**
Argo CD renders each chart itself, with the values its Application carries, and applies the result. Nothing runs `helm install` on the cluster: the history is git's, and each Application keeps its sync history.

**Example from our projects** — the app chart refuses to render half a configuration (`charts/app/templates/_helpers.tpl`, excerpt):
```text
{{- printf "%s:%s" (required "image.repository is required" .Values.image.repository) (include "app.version" .) -}}
{{- $tailnet := required "global.site.tailnet is required" .Values.global.site.tailnet -}}
```
An app with no image, or a site with no tailnet, fails at render time with that message, in `make check`, long before a pod would start wrong.

**Common mistake** — a misspelled values key (`resource:` instead of `resources:`) silently ignored. The app chart's schema turns it into an error.

### Do
1. 👀 In kube-charts: read `charts/app/values.yaml` top to bottom.
2. 👀 In homelab-infra: `make render` (raw: `uv run python tools/render.py --registry ghcr.io/<owner>`), then find homelab-ui's Deployment under `.cache/render`.
3. 👀 Compare it with homelab-ui's `devops/helm/values.yml`: which values came from the app, which from the chart's defaults?

### Check
1. Name three things the app chart refuses to render.
> [!success]- Answer
> An app without `image.repository`, a site without `global.site.tailnet`, a CronJob without `schedule` or `command` — and, through the schema, any values key it doesn't know.

## 2. From git to the cluster · ~2 h

### Learn
**Definitions**
- **GitOps** — the cluster's desired state lives in git, and an agent in the cluster keeps it in step ([[GitOps and Argo CD]]).
- **Application** — an Argo CD object: a source (a chart and its values), a destination (a namespace), a sync policy.
- **Root Application** — `homelab`, which renders `gitops/` into every other Application ("app of apps").
- **Sync wave** — the order of the first sync: lower waves first, each healthy before the next.
- **Self-heal / prune** — Argo CD undoes changes made by hand, and deletes what git no longer has.

**How it works**
```text
merge to main ─► release workflow: applies the tailnet policy, tags vA.B.C, merges main back into develop
root Application "homelab", targetRevision "*" ─► renders gitops/ at the newest tag
   ─► one Application per component and per app ─► synced in wave order, pruned, healed
```

**Example from our projects** — an entry of `gitops/values.yaml` and how an app's Application gets its values (`gitops/templates/apps.yaml`, excerpt):
```yaml
components:
  keycloak:
    namespace: identity
    wave: 10
    chart: local
```
```text
{{- $values := deepCopy ($app.values | default dict) }}
{{- $_ := set $values "global" (dict "site" $.Values.site "cluster" "homelab" "app" (omit $app "chart" "values")) }}
```
1. `wave: 10` — Keycloak waits for the database and the secrets, in lower waves.
2. An app's chart gets the registry's `values:`, plus `global.app`: its own registry entry (path, role, database…), which the app chart turns into environment variables.

**Common mistake** — "I fixed it with `kubectl edit` and it came back": self-heal put git's version back. Change git.

### Do
1. 👀 `make status` (raw: `kubectl --context homelab get nodes` and `kubectl --context homelab -n argocd get applications`) → every Application `Synced`, `Healthy`.
2. 👀 `kubectl --context homelab -n argocd get application homelab -o jsonpath='{.spec.source.targetRevision}{"\n"}{.status.sync.revision}{"\n"}'` → `*` and the commit of the newest tag.
3. 👀 Read `components:` in `gitops/values.yaml`: put the waves in order and say why each is where it is.

### Check
1. Keycloak never becomes healthy on a fresh cluster. What happens to the portal and the apps?
> [!success]- Answer
> They wait: the portal is in a later wave, and the apps come after it. Argo CD retries forever with backoff, so they sync once Keycloak is healthy.
2. Where does a setting win: the app chart's defaults, the app's `values.yml`, or the registry's `values:`?
> [!success]- Answer
> The registry's `values:`: Argo CD passes them on top of the app's chart, whose defaults are already the app's `values.yml` over kube-charts' `app` chart.

## 3. Your first real change · ~1.5 h

### Learn
**Definitions**
- **Diff** — the exact changes a sync would make; Argo CD shows it per Application.
- **Pin** — pointing the root Application at a branch or tag instead of the newest release: `make pin VERSION=<ref>`.
- **Rollout** — Kubernetes replacing a workload's pods after its template changed.

**How it works** — the loop: branch from develop → edit → `make check` → pull request to develop → `make pin VERSION=develop` to try it on the cluster → pull request develop → main → the release tags it → `make unpin`.

**Example from our projects** — Loki's retention lives in `gitops/values/loki.yaml`:
```yaml
retention_period: 720h
```
Changing it changes Loki's rendered config; Argo CD's diff for `loki` shows the old and new value before you release.

**Common mistake** — forgetting `make unpin` after trying develop: the cluster stays on develop and ignores every release after it.

### Do ✋ (undo given)
1. On a branch, set `retention_period: 744h`; `make check`; pull request to develop, merge.
2. `make pin VERSION=develop` (raw: `cd ansible && uv run ansible-playbook playbooks/pin.yml -e 'cluster_bootstrap_revision=develop'`); open `https://argocd.<tailnet>` → `loki` → **Diff**.
3. Undo: revert the commit on develop (`git revert <commit>`, pull request, merge), then `make unpin` (raw: `cd ansible && uv run ansible-playbook playbooks/pin.yml -e 'cluster_bootstrap_revision=*'`).

## 4. Releasing an app · ~1.5 h

### Learn
**Definitions**
- **Semantic version** — `MAJOR.MINOR.PATCH`: breaking / feature / fix ([[Semantic versioning]]).
- **Tag** — the git name of a release commit; CI publishes from it ([[CI with GitHub Actions]]).
- **OCI registry** — stores images *and* charts: GHCR for both.

**How it works**
Tag `vX.Y.Z` on main → the shared release workflow builds, scans, publishes and signs `ghcr.io/<owner>/<app>:X.Y.Z`, bakes the app's `devops/helm/values.yml` into kube-charts' `app` chart as `oci://ghcr.io/<owner>/charts/<app>` `X.Y.Z`, and starts homelab-infra's promote workflow → the pull request `deploy(<app>): X.Y.Z` changes `gitops/releases/<app>.yaml` and merges itself → homelab-infra tags a release → Argo CD syncs it ([[Homelab - Release an app]]).

**Example from our projects** — homelab-ui's own runtime settings, carried by its chart (`devops/helm/values.yml`, excerpt):
```yaml
port: 8080
user: 101
env:
  OIDC_CLIENT_ID: portal
probes:
  readiness:
    httpGet:
      path: /healthz
      port: http
resources:
  requests:
    cpu: 10m
    memory: 32Mi
  limits:
    memory: 128Mi
writablePaths:
  - /tmp
  - /etc/nginx/conf.d
```
The app owns how it runs; homelab-infra adds only what belongs to the homelab: its path, its role, its secrets.

**Common mistake** — re-pushing `v1.1.3` after a fix: the image and chart are cached under that version. Tag `v1.1.4`.

### Do
1. 👀 homelab-ui on GitHub → **Actions**: the last tag's `check` and `release` runs.
2. 👀 `helm show chart oci://ghcr.io/<owner>/charts/homelab-ui --version 3.0.1`; `cat gitops/releases/homelab-ui.yaml` in homelab-infra.
3. 👀 `gh pr list -R <owner>/homelab-infra --state merged --search "deploy(" --limit 5` → the last deployments.

### Check
1. Why does a new number skip every cache?
> [!success]- Answer
> Argo CD caches charts by version and the nodes cache images by tag; a new version is a new key in both, and the previous version stays published, so you can go back to it.

## 5. Undo · ~45 min

### Learn
**Definitions** — **roll back**: deploy the last version that worked. For one app, `make deploy APP=<app> VERSION=<previous>`; for the platform, `make pin VERSION=<vA.B.C>` ([[Homelab - Roll back]]).

**Common mistake** — rolling an app back past a database migration: the old code meets a newer schema. Restore the database first, or ship a fix forward.

### Check
1. You pinned `v2.0.0` during an incident, then merged a fix that was released as `v2.0.2`. Is it deployed?
> [!success]- Answer
> No: the root Application stays on `v2.0.0` until `make unpin` points it back at `*`, the newest tag.

**Milestone:** you can change, release and roll back anything on the homelab, and explain each step's raw command. Deep dives: [[Homelab deployment]] · [[kube-charts]] · [[Homelab - Release an app]].
