---
type: concept
domain: Data
level: intermediate
tags: [concept, data, postgresql, security]
updated: 2026-12-18
---

# Row-level security

> A PostgreSQL feature that filters rows per query according to **policies**: "a user sees and changes only rows where `owner` is them". The database enforces it on every query, whatever the application asks.

## Why it matters
Multi-user apps usually filter in code (`WHERE owner = ?`). Forget it once, and one user sees another's data. RLS makes the database the guard, so an application bug can't leak rows — authorisation in depth.

## How it works
```sql
ALTER TABLE t ENABLE ROW LEVEL SECURITY;
ALTER TABLE t FORCE ROW LEVEL SECURITY;          -- also for the table owner
CREATE POLICY owner_only ON t FOR ALL TO app_role
  USING (owner = current_user_name())            -- which rows are visible / can be updated or deleted
  WITH CHECK (owner = current_user_name());      -- which rows may be written
```
- With RLS on and no policy for a role, it sees **nothing** (fail closed).
- `USING` filters reads, updates, deletes; `WITH CHECK` validates inserts and updates.
- Superusers and roles with `BYPASSRLS` skip it; owners skip it unless `FORCE`.
- The "who" can be the database user, or — for a web app with one connection role — a value set per request (a setting, a JWT claim).

## In our projects
- **No service of the homelab uses RLS today.** Each app has its own database and checks ownership in its own code: [[Tasker]]'s owner-or-admin rule lives in tasker-service, and portal-service shows an issue only to its reporter or to `homelab-admins` ([[Tasker access and cards]]).
- Both used to rely on RLS, when a generic REST layer exposed their tables and the database was the only place a rule could live. Once a service of their own sat in front of the tables, the rule moved into the service, next to the rest of its domain.
- RLS is still the tool for a database shared by several applications, or reached by SQL that no service controls.

## Pitfalls we met
- An RLS policy is only as trustworthy as the identity it reads: a policy keyed on a request header trusts whatever set that header.

## Check yourself
1. Why `FORCE ROW LEVEL SECURITY`?
> [!success]- Answer
> The table's owner skips RLS by default. `FORCE` applies the policies to the owner too, so a connection as the owner, a migration or a mistake, can't read every row silently.
2. What does a role see on a table with RLS enabled and no policy for it?
> [!success]- Answer
> Nothing: no row is visible and no write is allowed. RLS fails closed.

## Go further
- [Row security policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html), [CREATE POLICY](https://www.postgresql.org/docs/current/sql-createpolicy.html).
