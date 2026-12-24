---
type: repository
project: "[[Homelab UI]]"
repo: https://github.com/<owner>/portal-service
language: Python 3.14 (FastAPI, pycraftcore)
status: active
tags: [repository, homelab, homelab-ui]
updated: 2026-12-24
---

# portal-service

> Each person's portal preferences — the theme and the Center style — for [[Homelab UI|homelab-ui]]'s three apps. Deployed on the [[Homelab]] at `/api/portal`, 2.0.0.

```text
 homelab-ui ──► https://homelab.<tailnet>/api/portal/v1/me/preferences ──► portal-service ──► PostgreSQL portal_service
                Bearer token: app:portal                                     preferences plugin    schema preferences
```

## What it serves
| Route | Does |
|---|---|
| `GET /v1/me/preferences` | your preferences; empty values for someone who never changed one |
| `PATCH /v1/me/preferences` | changes the fields sent; `null` resets one |

"You" are the token's `preferred_username`. Every `/v1` route needs the realm role `app:portal` ([[Access tokens and resource servers]]).

2.0.0 removed the issues plugin, its routes and its role `app:issues`; migration `003_drop_issues_schema.sql` drops the `issues` schema. Problems with a homelab UI are GitHub issues, from its card on the portal's Platform page ([[Homelab UI decisions]]). The table still has the columns of preferences the portal no longer uses (`cast`, the assistant's agent and model, auto-approve); dropping them is a follow-up.

## How it's built
```text
 src/bootstrap/    configuration · di · container · FastAPI routes (token identity, router, schemas)
        │ wires
        ▼
 src/preferences/  domain (Preferences, PreferencesChange) · application (use cases, ports) · adapter (PostgreSQL)
```

- Import-linter contracts in `.importlinter`, run by `make imports`, `make check`, pre-commit and CI ([[Architecture tests]]).
- Migrations in `migrations/`, applied by `pycraftcore-migrate` before each version starts ([[Database migrations]]).
- Built on [[pycraftcore]]: `BearerTokenMiddleware`, `RootPathMiddleware` for `/api/portal`, the migration runner.

## How it runs and ships
- Locally: `make install`, `make migrate`, `make run` (port 8005), with a PostgreSQL database and Keycloak settings in `.env`.
- Released like every app: a tag on main publishes the image and chart and deploys itself ([[Homelab - Release an app]]).

## Knowledge it uses
[[Hexagonal architecture]] · [[Access tokens and resource servers]] · [[Database migrations]] · [[PostgreSQL roles and privileges]]
