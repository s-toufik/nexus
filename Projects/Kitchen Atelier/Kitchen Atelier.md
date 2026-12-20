---
type: project
status: active
started: 2026-11-18
repos: [kitchen-atelier]
tags: [project, kitchen-atelier, python, homelab]
updated: 2026-12-20
---

# Kitchen Atelier

> The backend behind [[Homelab UI]]'s Kitchen page: versioned recipes and a French ingredient/macro catalog in PostgreSQL, the catalog kept fresh by a weekly job against ANSES's CIQUAL table. Not to be confused with the **kitchen *agent*** (chat, `agent-runtime/agents/kitchen`, already existed) — this project is the structured recipe-card app it now has real data to reason over.

## In one picture
![[Kitchen Atelier.canvas]]

## Why it exists
- **A real recipe card, not a chat transcript.** Scaling a recipe, tracking macros per portion and keeping a version you can go back to needs structured data and a UI built for it, not a conversation.
- **The kitchen agent gets to read it.** Through [[Agent toolbox]]'s `scope_kitchen`, the agent can query the same recipes and ingredients instead of only what's in the chat ([[Kitchen Atelier decisions]]).
- **Fits the shared homelab stack exactly.** No new database server, no new MCP server: its own database `kitchen_atelier` on the homelab's PostgreSQL, declared with `database: true` in the apps registry ([[Homelab data]]).

## What it does
- `POST /v1/recipes`, `GET /v1/recipes` — create and list recipes.
- `GET /v1/recipes/{id}/versions`, `POST /v1/recipes/{id}/versions`, `GET /v1/recipes/{id}/versions/{n}` — every save appends an immutable version; nothing is edited in place.
- `DELETE /v1/recipes/{id}` — removes the recipe and every one of its versions; no soft-delete, no undo ([[Kitchen Atelier decisions]]).
- `GET /v1/ingredients?q=…&source=…&limit=…&offset=…` — pages through the picked sources with per-100g macros: CIQUAL and custom by name, then store products, most scanned first. `source` repeats; without it, the catalog only (the recipe autocomplete).
- `GET /v1/products?q=…` — store products sold in France, from Open Food Facts, with their brand (the recipe autocomplete's **In stores**).
- A weekly CronJob re-downloads ANSES's CIQUAL bulk export and diffs it into the catalog; an unchanged week is a no-op.
- A nightly CronJob imports Open Food Facts' daily changes; the first run reads the full export (more than 13 GB, about an hour, 4 hours allowed).

## How it's built
| Part | Repository | Role |
|---|---|---|
| The API | [[kitchen-atelier]] | FastAPI, hexagonal layout, same shape as [[Agent runtime]] / [[Agent toolbox]] |
| Recipes | PostgreSQL, tables `kitchen.recipes` and `kitchen.recipe_versions` | one row per recipe, one per version ([[Kitchen Atelier structure]]) |
| Ingredients and products | PostgreSQL, tables `kitchen.ingredients` and `kitchen.products` | the CIQUAL-backed catalog and the store products ([[Kitchen Atelier ingredients]]) |
| Served to the browser | [[Homelab UI]]'s Kitchen page, through `/api/kitchen/…` with a token carrying the role `app:kitchen` | [[Homelab gateway and sign-in]] |
| Read by the agent | [[Agent toolbox]]'s `scope_kitchen` | curated read-only aliases of `postgres_*` tools, not the full wildcard; postgres-mcp's `mcp` role may read only this database |
| Deployed by | [[Homelab deployment]] | tag → image + chart → promote pull request in homelab-infra → Argo CD |

## Read it in this order
1. [[Kitchen Atelier structure]] — the hexagonal layers, the recipe/version domain model, why a save never edits history.
2. [[Kitchen Atelier ingredients]] — the CIQUAL catalog: where it comes from, how the refresh job stays a no-op most weeks.

Then [[Kitchen Atelier decisions]] and [[Kitchen Atelier guides]].

## Knowledge it uses
[[Hexagonal architecture]] · [[Dependency injection]] · [[PostgreSQL roles and privileges]] · [[Database migrations]] · [[Jobs and CronJobs]] · [[ASGI]] · [[asyncio]] · [[Data validation with pydantic and msgspec]] · [[Model Context Protocol]] · [[pycraftcore]]

## Where it stands (2026-12-20)
- **Deployed:** 1.0.2, the version in homelab-infra's `gitops/releases/kitchen-atelier.yaml`, built on app chart 1.0.1. The README was rewritten for 1.x on 2026-12-20.
- **1.0.0:** recipes moved from MongoDB to PostgreSQL, next to the catalog, in the app's own database `kitchen_atelier`; one migration, `001_create_kitchen_schema.sql`, creates the `kitchen` schema, run by the chart's PreSync Job. Every route checks a Keycloak access token with the role `app:kitchen` ([[Access tokens and resource servers]]).
- The CIQUAL refresh reads the 2025 edition's XML tables, with the 2020 Excel table as its fallback.

### Earlier (2026-12-06)
- **0.5.0, released:** one paged browse for every source, store products included and listed without a query; migration `012` indexes them by popularity ([[Kitchen Atelier decisions]]).
- **0.4.0, released:** `source=` on `GET /v1/ingredients`, behind the Ingredients page's **Source** list ([[Kitchen Atelier decisions]]).
- **0.3.7, released:** pycraftcore 7.1.1, so the jobs exit cleanly instead of being retried; the products refresh logs its progress and gets 4 hours.
- **Store products** from Open Food Facts (`kitchen.products`, nightly `refresh-products`) since 0.3.4.

### Earlier (2026-11-19)
- **Deployed and refreshing for real:** 0.3.1 fixed a `PYTHONPATH` bug that crashed the refresh job's console-script entrypoint (`ModuleNotFoundError: No module named 'src'` — the ASGI app was never affected, only the CronJob); the catalog has since refreshed successfully against the live CIQUAL fallback dataset (3186 ingredients).
- **0.3.2, released:** `GET /v1/ingredients` fixed to actually honour `?q=…` ([[Kitchen Atelier decisions]]) — it silently ignored it before, always returning the unfiltered default page. homelab-ui's Ingredients and Recipes pages (`v2.5.1`) gained real search on top of this fix, and Ingredients gained a mobile card layout.
- **0.3.3, built, not yet deployed:** `DELETE /v1/recipes/{id}` (cascades to every version), a 422 handler so a validation failure reads as a real sentence instead of `[object Object]`, and homelab-ui (`v2.5.2`) gained a Recipes **Delete** button, an Ingredients **Details** button reusing the editor's full-nutrient-card modal, and a fixed ingredient-row control layout ([[Kitchen Atelier decisions]]).
- **`CIQUAL_DATASET_URL`'s primary host has been unreliable** (503s) in practice; the fallback (`CIQUAL_FALLBACK_DATASET_URL`, a Zenodo mirror) is what's actually served the real homelab so far.
- **Next:** see the [[Log]].
