---
type: concept
domain: Data
level: intermediate
tags: [concept, data, api]
updated: 2026-11-08
---

# PostgREST

> A server that turns a PostgreSQL schema into a REST API automatically: tables become endpoints, `GET /workflows?owner=eq.alice` becomes a `SELECT`, and the database's roles and policies are the API's security.

## Why it matters
A lot of backend code is just "check who you are, then CRUD on a table". PostgREST removes that layer: the schema *is* the API, and authorisation lives where the data is. It's a different architecture to know — and a good lesson in pushing logic down to the database.

## How it works
- Connects as an **authenticator** role, then for each request `SET ROLE` to the request's role (anonymous role, or one from a JWT).
- Exposes only the configured schemas (`PGRST_DB_SCHEMAS`).
- Query syntax: filters `?col=eq.value`, `select=`, `order=`, `limit=`; `POST` inserts, `PATCH` updates, `DELETE` deletes; `Prefer: return=representation`.
- **Pre-request function** runs before every request (`PGRST_DB_PRE_REQUEST`) — a hook for checks.
- Request headers available in SQL: `current_setting('request.headers')`.
- Schema cache reloaded by `NOTIFY pgrst, 'reload schema'`.

## In our projects
The Issues page's API: release `postgrest-issues`, schema `issues`, anonymous role `issues_web`, pre-request `issues.check_request` (gateway secret + user present), RLS so a report is filed under your own name, behind Caddy at `/api/issues/` ([[Homelab data]]).

Tasker used the same pattern until it needed to run tasks and send notifications: a schema can store rows, not run a scheduler or talk to Kafka. It moved to a service of its own, [[Tasker]] ([[Homelab decisions]]). That's PostgREST's limit: great for "check who you are, then CRUD", not for behaviour.

## Check yourself
1. What would happen if `PGRST_DB_PRE_REQUEST` were removed?
> [!success]- Answer
> Nothing would check that a request came through Caddy. Anyone reaching PostgREST directly could set `Remote-User` to someone else's name, and RLS would let them file reports as that person, since the policies trust that header.
2. Where does PostgREST get the identity it passes to SQL?
> [!success]- Answer
> From the request's headers, which PostgREST exposes as `request.headers`: `Remote-User`, set by Caddy from your signed-in session. `current_username()` reads it, after `check_request()` has proved, with `X-Gateway-Secret`, that Caddy set it.

## Go further
- [PostgREST docs](https://docs.postgrest.org/), especially [authentication](https://docs.postgrest.org/en/stable/references/auth.html) and [API](https://docs.postgrest.org/en/stable/references/api.html).
