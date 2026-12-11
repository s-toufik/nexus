---
type: concept
domain: Data
level: intermediate
tags: [concept, data, postgresql, security]
updated: 2026-12-11
---

# PostgreSQL roles and privileges

> In PostgreSQL, users and groups are both **roles**. A role may log in or not, may be a member of other roles, and holds **privileges** (`SELECT`, `INSERT`, `USAGE`, `EXECUTE`…) on objects. Ownership gives everything.

## Why it matters
"One superuser for every app" is the default mistake. Separate roles with only the privileges each app needs limit what a bug, an injection or a leaked password can do — and make audits readable.

## How it works
- `CREATE ROLE app LOGIN PASSWORD '…'`; `NOLOGIN` roles are groups.
- `GRANT issues_web TO postgrest` — membership. With `INHERIT` a member automatically has the group's privileges; with `NOINHERIT` it must `SET ROLE` to use them.
- Privileges are per object: `GRANT USAGE ON SCHEMA s`, `GRANT SELECT ON TABLE t`, `GRANT EXECUTE ON FUNCTION f`. `PUBLIC` = everyone.
- `ALTER DEFAULT PRIVILEGES` applies grants to tables created later.
- **Predefined roles**: `pg_read_all_data`, `pg_write_all_data` (all tables, no DDL), `pg_monitor`…
- **Owner** of an object can do anything to it (but see `FORCE ROW LEVEL SECURITY`).
- Attributes: `SUPERUSER`, `CREATEDB`, `CREATEROLE`, `BYPASSRLS` — avoid them for apps.

## In our projects
- CloudNativePG creates and maintains the roles declared in `repository/postgres/values.yaml.gotmpl`: `issues_web` (NOLOGIN), `postgrest` (LOGIN, NOINHERIT, member of `issues_web`), `keycloak` and `agent_runtime` (each the owner of its database), `mcp` (`pg_read_all_data`, + `pg_write_all_data` if write is on), and one login per backend service: `kitchen_atelier`, `tasker_service`, `notification_service` ([[Homelab data]]).
- The service roles get rows, not the schema: migration `014` gives `tasker_service` `USAGE` on `tasker` and DML on its tables, and sets it `NOBYPASSRLS`; the migrations themselves run as `postgres`, so a service can't alter its own tables.
- `REVOKE ALL ON SCHEMA <schema> FROM PUBLIC` before any grant, and `REVOKE CREATE ON SCHEMA public FROM PUBLIC` (migration `005`).
- Your own apps use `homelab` (owner of database `homelab`) or, better, a role of their own ([[Homelab - Connect to the databases#Give an app its own PostgreSQL user]]).

## Pitfalls we met
- PostgREST must be `NOINHERIT`: it logs in with almost no rights and only gains `issues_web`'s when it switches for a request.
- Retiring a role takes the grants away first: migration `014` revoked `tasker_web`'s rights and membership, then `DROP ROLE` (a role that still holds privileges can't be dropped).

## Check yourself
1. What does `NOINHERIT` change for `postgrest`?
> [!success]- Answer
> Being a member of `issues_web` gives `postgrest` nothing by itself: it logs in with almost no rights, and only has `issues_web`'s privileges after `SET ROLE issues_web` for a request. A leaked `postgrest` password alone opens nothing.
2. Why revoke `CREATE` on schema `public` from `PUBLIC`?
> [!success]- Answer
> By default every role may create objects in `public`. Revoking it means no app can add tables or functions there, including a function another role might call by mistake (a classic search-path attack).
3. Can `mcp` with `pg_write_all_data` add a column?
> [!success]- Answer
> No. `pg_write_all_data` gives `INSERT`, `UPDATE` and `DELETE` on all tables, but not DDL: `ALTER TABLE … ADD COLUMN` needs ownership of the table.

## Go further
- [Database roles](https://www.postgresql.org/docs/current/user-manag.html), [Privileges](https://www.postgresql.org/docs/current/ddl-priv.html), [Predefined roles](https://www.postgresql.org/docs/current/predefined-roles.html).
