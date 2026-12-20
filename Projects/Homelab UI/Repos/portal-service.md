---
type: repository
project: "[[Homelab UI]]"
repo: https://github.com/<owner>/portal-service
language: Python 3.14 (FastAPI, pycraftcore)
status: active
tags: [repository, homelab, homelab-ui]
updated: 2026-12-20
---

# portal-service

> The portal's own data: each person's preferences and the issues they report from [[Homelab UI|homelab-ui]]. Deployed on the [[Homelab]] at `/api/portal`, 1.0.2 today.

```text
 homelab-ui ──► https://homelab.<tailnet>/api/portal/v1/…  ──► portal-service ──► PostgreSQL portal_service
                Bearer token: app:portal                         preferences plugin    schema preferences
                (issue routes also app:issues)                   issues plugin         schema issues
```

## What it serves
| Route | Does |
|---|---|
| `GET`, `PATCH /v1/me/preferences` | your theme, cast, Center style, assistant agent and model, auto-approve; `null` resets a field |
| `POST /v1/issues` | reports an issue: title, description, page, browser, an optional screenshot (PNG, JPEG or WebP, 2 MB at most) |
| `GET /v1/issues` | your issues, or every issue for `homelab-admins` |
| `GET /v1/issues/{id}/screenshot` | the screenshot of an issue you may see |
| `PATCH /v1/issues/{id}` | `open`, `fixed` or `wont_fix`; admins only |

"You" are the token's `preferred_username`. Every `/v1` route needs the realm role `app:portal`; the issue routes also need `app:issues`, which the homelab registry declares as the app's `extraRoles` ([[Homelab decisions]]). See [[Access tokens and resource servers]].

## How it's built
```text
 src/bootstrap/    configuration · di · container · FastAPI routes (token identity, routers, schemas)
        │ wires
        ▼
 src/preferences/  domain (Preferences, PreferencesChange) · application (use cases, ports) · adapter (PostgreSQL)
 src/issues/       domain (Issue, IssueAccess, Requester) · application (use cases, ports) · adapter (PostgreSQL)
```

- Each plugin owns its schema and never imports the other: import-linter contracts in `.importlinter`, run by `make imports`, `make check`, pre-commit and CI ([[Architecture tests]]).
- Migrations in `migrations/`, applied by `pycraftcore-migrate` before each version starts ([[Database migrations]]).
- Built on [[pycraftcore]]: `BearerTokenMiddleware`, `RootPathMiddleware` for `/api/portal`, the migration runner.

## How it runs and ships
- Locally: `make install`, `make migrate`, `make run` (port 8005), with a PostgreSQL database and Keycloak settings in `.env`.
- Released like every app: a tag on main publishes the image and chart and deploys itself ([[Homelab - Release an app]]).

## Knowledge it uses
[[Hexagonal architecture]] · [[Access tokens and resource servers]] · [[Database migrations]] · [[PostgreSQL roles and privileges]]
