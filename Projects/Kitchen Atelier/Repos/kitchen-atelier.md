---
type: repository
project: "[[Kitchen Atelier]]"
repo: kitchen-atelier
language: Python
status: active
tags: [repository, kitchen-atelier, python]
updated: 2026-12-18
---

# kitchen-atelier

> The API behind [[Homelab UI]]'s Kitchen page: recipes and versions, a CIQUAL-backed ingredient catalog and store products, all in PostgreSQL. FastAPI, hexagonal, same shape as [[Agent runtime]] / [[Agent toolbox]].

## Layout
| Path | What it holds |
|---|---|
| `src/kitchen_atelier/domain/` | `recipe/` (recipe, version, draft, ingredient line, unit), `ingredient/` — no framework imports |
| `src/kitchen_atelier/application/` | inbound/outbound ports, use cases (create/save/list recipes, search ingredients, refresh catalog) |
| `src/kitchen_atelier/adapter/outbound/sql/` | the recipe, ingredient and product repositories on the `kitchen` schema |
| `src/kitchen_atelier/adapter/outbound/ingestion/` | the CIQUAL download + parser |
| `src/kitchen_atelier/adapter/outbound/openfoodfacts/` | the Open Food Facts export reader |
| `migrations/` | the SQL migrations, run by the chart's PreSync Job |
| `src/bootstrap/` | configuration, DI, the FastAPI app, the refresh job's CLI entrypoint |
| `devops/docker/`, `devops/helm/values.yml` | the image, and its chart values (port 8002, env, the migrations Job, the two CronJobs) |
| `.importlinter` | Import contracts: the layers, no framework or pycraftcore in `domain/`, no transport or storage in `application/` ([[Architecture tests]]) |

## How it runs
`make run` (`uv run granian …`) serves the FastAPI app on `:8002`. Config follows [[pycraftcore]]'s `root.yml` + `connector`/`operation` profile pattern, same as agent-runtime and agent-toolbox.

## How it's released
Tag on `main` → image + chart on kube-charts' `app` chart → the promote pull request in homelab-infra → Argo CD ([[Homelab - Release an app]], [[Homelab deployment]]). First released as `0.3.1` (2026-11-19), fixing a `PYTHONPATH` bug in the refresh job's entrypoint.

## Knowledge it uses
[[Hexagonal architecture]] · [[Dependency injection]] · [[ASGI]] · [[Data validation with pydantic and msgspec]] · [[pycraftcore]]
