---
type: decisions
project: "[[Kitchen Atelier]]"
tags: [kitchen-atelier, decisions]
updated: 2026-12-18
---

# Kitchen Atelier decisions

Newest first.

## 2026-12-17 — Everything in the app's own PostgreSQL database
- **Context:** the rebuilt homelab runs one PostgreSQL (CloudNativePG) with a database and a role per app, and no MongoDB.
- **Decision:** 1.0.0 keeps recipes in `kitchen.recipes` and `kitchen.recipe_versions` (ingredient lines, steps and sensory notes as `jsonb`), next to `kitchen.ingredients` and `kitchen.products`, in the database `kitchen_atelier`. One migration, `001_create_kitchen_schema.sql`, replaces the earlier ones. postgres-mcp's `mcp` role may connect to this database and read it, so `scope_kitchen`'s aliases are `postgres_*` tools only.
- **Why:** one store, one backup (Barman Cloud to Garage), one set of credentials from OpenBao; a recipe and its versions fit rows with a few `jsonb` columns.
- **Consequences:** supersedes the 2026-11-18 decisions on a `kitchen` schema in the shared `homelab` database and recipes in MongoDB.

## 2026-12-06 — One paged browse for every ingredient source
- **Context:** the Ingredients page must never load everything: 50 rows a page for every source and every search. Store products only appeared after three letters, and a catalog search returned up to 200 rows at once.
- **Decision:** `GET /v1/ingredients` takes `q`, `limit`, `offset` and a repeated `source`. One `BrowseIngredients` use case pages through the catalog sources by name, then into `kitchen.products`, most scanned first; with no query, store products are browsed too. Without `source`, the API keeps to the catalog (CIQUAL and custom), as the recipe autocomplete expects. Migration `012` indexes `kitchen.products (popularity DESC, name)`.
- **Why:** one endpoint, one pager, one order. The page doesn't have to merge two lists or guess where one ends.
- **Alternatives:** keep `/v1/products` for the page and merge in the browser (two pagers, uneven pages); one SQL `UNION ALL` over both tables (different columns, and the catalog's name order and the stores' popularity order can't share an index).
- **Consequences:** a page that crosses from the catalog to the stores costs one `count(*)` on the catalog. Deep offsets in the 848,959 products get slower; nobody pages that far, and a search narrows it.

## 2026-12-05 — Filter ingredients by source in the API
- **Context:** the Ingredients page wanted a **Source** list (CIQUAL, Added here — now **Custom** — and Open Food Facts).
- **Decision:** `GET /v1/ingredients` takes `source=` for the list and the search; the repository adds `source = …` to its query. Store products stay on `GET /v1/products`, so the page asks the catalog for CIQUAL and Added here, and only the stores for Open Food Facts.
- **Why:** the list is paged on the server. Filtering the 50 rows the page holds would give short pages and hide matches on later ones.
- **Alternatives:** a filter in the page (wrong with paging); a `/v1/sources` endpoint for the options (three fixed values, the page already names them).

## 2026-12-05 — A full product import gets 4 hours and logs its progress
- **Context:** the first full Open Food Facts import reads more than 13 GB and takes about an hour. The CronJob's default deadline is 1 hour, and the job logged only its start and its end, so a run looked stuck and could be killed halfway.
- **Decision:** `refresh-products` sets `activeDeadlineSeconds: 14400`, and `RefreshProductCatalog` logs every 100,000 products saved.
- **Consequences:** a run killed halfway leaves a partial catalog that the daily runs never complete; run it once with `--full` ([[Kitchen Atelier - Refresh the ingredient catalog]]).

## 2026-11-19 — Saving a recipe without an ingredient or a step showed `[object Object]`
- **Context:** `RecipeDraftSchema` requires `ingredients: list[...] = Field(min_length=1)` and `steps: list[...] = Field(min_length=1)` — nothing in the editor stops you from hitting Save before adding either. That request fails Pydantic's own validation before the route handler ever runs, and FastAPI's default 422 body is `{"detail": [{"loc": …, "msg": …, "type": …}, …]}` — an *array* of error objects, not the `{"detail": "<string>"}` shape every other error on this API uses (404, 409, and now the same 422 for any other validation failure).
- **Decision:** homelab-ui's `KitchenApiClient` read `body.detail` and handed it straight to `new Error(...)`; passed a plain array, JS's `Error` constructor stringifies it with `String()`, which is `"[object Object]"` for an array of objects. Fixed both ends: kitchen-atelier now registers a `RequestValidationError` handler (`fastapi_api.py`) that joins Pydantic's `msg` fields into one readable string, matching the `detail_handler` convention `RecipeNotFound`/`StaleVersion` already use; the frontend's `detail()` helper also now only trusts `body.detail` when it's actually a string, falling back otherwise, so a differently-shaped error can never render as `[object Object]` again regardless of its source.
- **Why:** fixing only one end leaves the other side still fragile — the backend fix gives a real message *today*, the frontend guard means a shape neither of us anticipated still degrades to a generic fallback instead of garbage text.
- **Consequences:** none of `RecipeDraft`'s own domain-level `ValueError`s (title, portions, prep/cook time) needed the same treatment — every one of them is already mirrored by an equivalent Pydantic `Field` constraint on the schema, so Pydantic's validation always catches a bad request first.

## 2026-11-19 — Deleting a recipe removes every version, no soft-delete
- **Decision:** `DELETE /v1/recipes/{id}` (`DeleteRecipe` use case) removes the recipe document and every one of its version documents from MongoDB in one call — `RecipeNotFound` (404) if it's already gone. homelab-ui's Recipes page gained a **Delete** button per card, confirmed with a native `confirm()` naming the recipe, matching the pattern `restart()`/`remove()` already use on the Kubernetes page.
- **Why:** a recipe's versions only ever exist to be read *through* that recipe (`GET /v1/recipes/{id}/versions`) — an orphaned version with no recipe document is unreachable dead data, not a useful trail. A soft-delete (`status: 'deleted'`) was considered and dropped: nothing in this app reads deleted recipes back, so it would be a flag nothing ever checks.
- **Consequences:** this is the first hard delete in the API — there is no undo. The confirm dialog says so explicitly.

## 2026-11-19 — `GET /v1/ingredients` never actually searched
- **Context:** the autocomplete in a recipe's ingredient row, and the Ingredients page's own search box, always showed the same unfiltered first page no matter what was typed.
- **Decision:** `ingredient_router.py`'s route took `query: str | None = Query(default=None)` — FastAPI binds a query parameter to the Python argument's own name unless told otherwise, so it only ever read `?query=…`. Every caller (`IngredientRepository.search()`, matching the contract [[Kitchen Atelier ingredients]] already documented) sends `?q=…`. `query` stayed `None` on every request, so `list_or_search` always took its `else` branch — a silent, valid-looking response, never an error. Fixed with `Query(default=None, alias="q")`, keeping the internal name `query` but reading `q` off the wire.
- **Why:** no test called this endpoint at all, so a parameter-name typo that returns a *plausible* wrong answer (a real page of ingredients, just not a relevant one) had nothing to catch it.
- **Consequences:** homelab-ui's Ingredients page also gained its own search box (debounced, hits `search()` instead of `listAll()` above 2 characters, capped at 200 results, pagination hidden while searching) and a card layout below 767px replacing the 6-column table — the table's own `overflow-x: auto` scroller, nested inside the page's vertical scroll, was the likely cause of a separate "stuck, can't scroll past it" report on phones.
- **Context:** the catalog started with just kcal/protein/carb/fat per 100g — enough for a recipe card, but CIQUAL itself publishes 74 constituents per food (sugars breakdown, 13 named fatty acids, 12 minerals, 14 vitamins, food classification), and the person wanted all of it stored and a way to see it.
- **Decision:** `domain/ingredient/` is one file per concept (`Food`, `FoodIdentity`, `FoodClassification`, `NutritionalComposition` and its six nested dataclasses), every nutrient typed `Decimal | None` (never a bare `float`, never a `0` default). Postgres keeps the frequently-sorted fields as real columns and the rest in one `nutrition jsonb` column shaped exactly like the domain type, Decimals round-tripped through it as strings. `GET /v1/ingredients/{ciqual_code}` exposes the whole thing; the four headline macros stay as their own top-level JSON fields too, unchanged, so nothing that already read them had to change.
- **Why:** `None` is not `0` — CIQUAL marking a value "not measured" (e.g. no B12 in a potato) is a different fact than "measured as zero," and the original design erased that distinction by defaulting everything to 0. `Decimal` instead of `float` because these are precise lab-measured values, not computed ones — nothing here should pick up binary-float rounding error.
- **Alternatives:** a flat `details: dict[str, float | str]` bag (what this actually started as, mid-session) — works, but gives every value an untyped, undocumented key instead of a named field a reader (or `ty`) can check; one `numeric` column per nutrient (~70 columns for data nothing ever filters or sorts on — the kind of thing JSONB exists for).
- **Consequences:** a future nutrient CIQUAL adds is one line in `CiqualRowMapper`'s `_NUTRIENT_FIELDS` table and one dataclass field, not a migration for most cases (a wholly new *section* still needs one, for its own JSON key); `GetOrCreateIngredient`'s custom-ingredient path only ever fills the four headline macros, leaving classification empty and every other nutrient `None` — correct, since a person typing in a name has no CIQUAL data to offer.

## 2026-11-18 — A schema inside `homelab`, not a database of its own
- **Context:** `postgres-mcp`'s `DATABASE_URI` is hard-wired to the single `homelab` database ([[Homelab data]]); a new database would be invisible to it.
- **Decision:** the ingredient catalog lives in a new `kitchen` schema inside the existing `homelab` database, owned outright by a new login role `kitchen_atelier` (`CREATE SCHEMA kitchen AUTHORIZATION kitchen_atelier`) — the same idea as Tasker's `tasker_web`, but with real `LOGIN` rights since kitchen-atelier is a backend service, not a browser talking to PostgREST.
- **Why:** it rides the existing nightly `pg_dump --dbname=homelab` backup for free, and it's reachable by `postgres-mcp` (and so the kitchen agent) without touching the shared MCP pod at all.
- **Alternatives:** a new `kitchen` database (invisible to `postgres-mcp` without reconfiguring it); reusing the shared `mcp` role (full `pg_read_all_data`/`pg_write_all_data` across every schema — far more than one service's own table needs).
- **Consequences:** a `kitchen_atelier` role and its Secret join `repository/postgres/values.yaml.gotmpl` and `scripts/secrets.sh`; the schema's migration lives in `repository/db-migrate` like every other one.

## 2026-11-18 — Recipes in their own MongoDB database, not an agent's
- **Decision:** a new `kitchen` Mongo database (not `agent_kitchen`, which is the kitchen agent's own conversation-checkpoint database) — recipes aren't a conversation, they outlive any one chat.
- **Why:** mixes badly with the agent's per-agent `agent_<name>` convention ([[Homelab data]]) if named the same way; a clean separate database makes it obvious which data is "the app's" versus "one conversation's memory".
- **Alternatives:** storing recipes as structured messages inside `agent_kitchen` (ties the data's lifetime to the agent's memory retention, and the homelab-ui page would need to parse conversation history to render a recipe card).
- **Consequences:** `mongodump` already dumps every database with no `--db` flag, so this is backed up with zero infrastructure changes; the service connects with the existing root/`mcp` Mongo credential (Secret `mongodb`) rather than a dedicated per-app account, since MongoDB here has no per-database least-privilege account mechanism yet — a gap shared with every other consumer of this MongoDB instance, not new to this project.

## 2026-11-18 — Immutable version snapshots, not a mutable recipe
- **Decision:** `SaveRecipeVersion` always appends the next version number as a full snapshot (title, ingredients, steps, macros); it never edits a stored version. Selecting an older version renders it read-only; editing always resumes from a draft of the *latest* version. A save whose `based_on_version` is no longer the latest is refused with `StaleVersion` (HTTP 409) instead of silently overwriting someone's concurrent edit.
- **Why:** real history — "what did this recipe look like before I changed the sauce" — needs more than a `+/-` counter with no persistence behind it (which is what the original mockup had).
- **Alternatives:** one mutable recipe row with an `updated_at` (loses history entirely); a full event log of every field change (more machinery than a home kitchen app needs).
- **Consequences:** an ingredient line's macros are denormalized onto the version at save time, so a later CIQUAL catalog refresh never changes an already-saved recipe's numbers; homelab-ui's `RecipeEditorStore` has to distinguish "editing the live draft" from "viewing a past version" ([[Homelab UI page - Kitchen]]).

## 2026-11-18 — `scope_kitchen` gets a curated read-only tool list, not the `mongodb_*`/`postgres_*` wildcard
- **Decision:** [[Agent toolbox]]'s `scope_kitchen` lists specific tools (`mongodb_find`, `mongodb_aggregate`, `mongodb_collection_schema`, `mongodb_collection_indexes`, `mongodb_list_collections`, `postgres_list_schemas`, `postgres_list_objects`, `postgres_get_object_details`, `postgres_execute_sql`, plus `python_executor`) instead of the broad wildcard `scope_analysis` uses.
- **Why:** the kitchen agent should be able to query kitchen data — recipes, ingredients — not every collection and schema the shared MongoDB/PostgreSQL instances happen to also hold ([[Agent toolbox decisions]], "Tools served by scope, one endpoint each").
- **Alternatives:** `mongodb_*`/`postgres_*` wildcards like `scope_analysis` (the agent could then read Tasker's workflows, other agents' conversations — anything in either instance); a brand-new MCP server scoped to just `kitchen`/`homelab.kitchen` (a pod and a connector to maintain for one agent).
- **Consequences:** a new Mongo collection or Postgres table the kitchen agent should see needs its tool added to the list by hand, same as any other scope.

## No `/mcp` tools for writing recipes
- **Decision:** `scope_kitchen`'s `postgres_execute_sql` still runs through the shared `mcp` Postgres role ([[Homelab data]]) — the same read-only-unless-the-write-switch-is-on account every other scope's SQL tool uses — and no Mongo write tool is listed; the agent *reads* recipes and ingredients but writes through the homelab-ui page like a person would.
- **Why:** a chat agent silently rewriting someone's saved recipe is a worse failure mode than it suggesting one and a person saving it.
