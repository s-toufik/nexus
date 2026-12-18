---
type: concept
domain: Data
level: beginner
tags: [concept, data]
updated: 2026-12-18
---

# Database migrations

> Versioned, ordered scripts that change a database's schema step by step. A table in the database records which ones ran, so any copy of the database can be brought to the latest version — and back.

## Why it matters
The schema is code. Changing it by hand on a running database means nobody knows what's there, and a rebuild can't reproduce it. Migrations make schema changes reviewable, repeatable and deployable like everything else.

## How it works
- Files numbered or timestamped: `001_create_roles.sql`, `002_…`. Each has an **up** (apply) and a **down** (undo).
- The tool (dbmate, Flyway, Liquibase, Alembic…) keeps a `schema_migrations` table, applies the pending files in order, usually each in a transaction.
- Rules: **never edit an applied migration** (write a new one); make them **idempotent** where possible (`IF NOT EXISTS`); separate schema and data changes; think about running code during the change (**expand → migrate → contract** for zero downtime).

## In our projects
- Every service keeps its own migrations in `migrations/` of its repository: `001_create_conversation_schema.sql` in agent-runtime, for example. Each file has a `-- migrate:up` and a `-- migrate:down` part.
- **pycraftcore-migrate** applies them: it takes an advisory lock, so two pods never migrate at once, runs each pending `up` in its own transaction, and records it in `schema_migrations`. It never runs a `down`.
- In the homelab, the app chart runs it as an Argo CD `PreSync` Job before every sync. If it fails, the sync stops and the old version keeps running ([[Homelab data]]). Locally, `make migrate` runs the same command.
- Roles and databases themselves are declared by the `postgres` chart, one per app; migrations handle what lives inside the database.

## Pitfalls we met
- A `down` that's never been tested is a guess. Try it on a copy.
- The old version keeps running on the new schema until the rollout ends, and again after a rollback. A migration must leave the schema usable by the previous version.

## Check yourself
1. Why must you never edit `001_create_conversation_schema.sql` now that it ran?
> [!success]- Answer
> It already ran in the homelab and is recorded in `schema_migrations`, so pycraftcore-migrate will never run it again: your edit never reaches that database, yet a fresh one would get it. The two would differ silently. Write a new migration instead.
2. Describe expand → migrate → contract for renaming a column used by a running app.
> [!success]- Answer
> Expand: add the new column and fill it, keeping the old one in step (both written, or a trigger). Migrate: deploy the app reading and writing the new column. Contract: once nothing uses the old column, drop it in a later migration. At every step, the running code works with the schema in place.

## Go further
- [dbmate](https://github.com/amacneil/dbmate), whose file format pycraftcore-migrate reads.
- [Evolutionary database design](https://martinfowler.com/articles/evodb.html) (Martin Fowler).
