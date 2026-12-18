---
type: concept
domain: Data
level: intermediate
tags: [concept, data, postgresql, security]
updated: 2026-12-18
---

# PostgreSQL roles and privileges

> In PostgreSQL, users and groups are both **roles**. A role may log in or not, may be a member of other roles, and holds **privileges** (`SELECT`, `INSERT`, `USAGE`, `EXECUTE`…) on objects. Ownership gives everything.

## Why it matters
"One superuser for every app" is the default mistake. Separate roles with only the privileges each app needs limit what a bug, an injection or a leaked password can do — and make audits readable.

## How it works
- `CREATE ROLE app LOGIN PASSWORD '…'`; `NOLOGIN` roles are groups.
- `GRANT readers TO app` — membership. With `INHERIT` a member automatically has the group's privileges; with `NOINHERIT` it must `SET ROLE` to use them.
- Privileges are per object: `GRANT USAGE ON SCHEMA s`, `GRANT SELECT ON TABLE t`, `GRANT EXECUTE ON FUNCTION f`. `PUBLIC` = everyone.
- `ALTER DEFAULT PRIVILEGES` applies grants to tables created later.
- **Predefined roles**: `pg_read_all_data`, `pg_write_all_data` (all tables, no DDL), `pg_monitor`…
- **Owner** of an object can do anything to it (but see `FORCE ROW LEVEL SECURITY`).
- Attributes: `SUPERUSER`, `CREATEDB`, `CREATEROLE`, `BYPASSRLS` — avoid them for apps.

## In our projects
- The `postgres` chart declares the roles, and CloudNativePG creates and maintains them ([[Homelab data]]):
  - one login role per app with `database: true` in the apps registry, named like the app with underscores (`tasker_service`), owner of a database of the same name;
  - `keycloak`, owner of Keycloak's database;
  - `mcp`, which owns nothing and is a member of `pg_read_all_data` and `pg_monitor`, for the PostgreSQL MCP server.
- Each password is generated in the cluster and stored in OpenBao at `postgres/<consumer>`. The app reads it from its Secret `<app>-postgres` ([[Homelab secrets]]).
- Each app's migrations run as its own role, so what an app creates belongs to it and nobody else can change it ([[Database migrations]]).

## Pitfalls we met
- An app that owns its database can change its own schema: ownership is all or nothing. The fence is between apps, one database each, not inside one.
- Retiring a role takes the grants away first: a role that still holds privileges or owns objects can't be dropped.

## Check yourself
1. Why does every app get its own role and database rather than one shared `homelab` role?
> [!success]- Answer
> Blast radius. A leaked password or an injection in one app reaches only that app's database. Each role can be rotated alone, and the database's logs and connection counts say which app did what.
2. Why revoke `CREATE` on schema `public` from `PUBLIC`?
> [!success]- Answer
> By default (before PostgreSQL 15) every role may create objects in `public`. Revoking it means no role can add tables or functions there, including a function another role might call by mistake (a classic search-path attack).
3. Can `mcp`, a member of `pg_read_all_data`, add a column?
> [!success]- Answer
> No. `pg_read_all_data` gives `SELECT` on every table and `USAGE` on every schema, nothing else. `ALTER TABLE … ADD COLUMN` needs ownership of the table.

## Go further
- [Database roles](https://www.postgresql.org/docs/current/user-manag.html), [Privileges](https://www.postgresql.org/docs/current/ddl-priv.html), [Predefined roles](https://www.postgresql.org/docs/current/predefined-roles.html).
