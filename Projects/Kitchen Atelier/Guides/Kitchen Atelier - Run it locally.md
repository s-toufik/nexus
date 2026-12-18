---
type: guide
project: "[[Kitchen Atelier]]"
tags: [guide, kitchen-atelier]
updated: 2026-12-18
---

# Kitchen Atelier - Run it locally

> Get the API answering on your Mac, against your own PostgreSQL.

**Where:** on your Mac, in `kitchen-atelier` · **All guides:** [[Kitchen Atelier guides]]

## 1. Set up
1. Install the toolchain:
   - `uv sync --group dev`
2. Fill in the connections:
   - `cp .env.example .env`
   - edit `.env`: the `DATABASE_*` fields and `DATABASE_URL`, and the realm's `OIDC_*` fields ([[Access tokens and resource servers]]).
   - create the schema: `uv run pycraftcore-migrate migrations` (reads `DATABASE_URL`).
3. Check: `make check` — raw: lint + `uv run lint-imports .importlinter` + typecheck + `uv run pytest -q`.

## 2. Run it
1. Start the API:
   - `make run`
2. Check: `curl http://localhost:8002/actuator/health` → `200`.
3. Try an endpoint with a token that has the role `app:kitchen`: `curl -H "Authorization: Bearer $TOKEN" 'http://localhost:8002/v1/ingredients?q=beurre'` → a JSON page (empty until the catalog has been refreshed at least once).

## 3. Load the ingredient catalog once
1. `make refresh_ingredients`
2. Check the log: the number of rows written; a second run right after should write 0 (the diff is a no-op).

## If it goes wrong
- Connection refused: check `DATABASE_*` in `.env` against the PostgreSQL you run.
- `relation "kitchen.…" does not exist`: run the migrations first.
- `401`: no token or an expired one; `403`: the token lacks `app:kitchen`.

## Why it works
- [[Kitchen Atelier structure]] — the layers `make run` wires together.
- [[Kitchen Atelier ingredients]] — what `make refresh_ingredients` actually does.
