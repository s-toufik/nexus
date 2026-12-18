---
type: concept
domain: Data
level: beginner
tags: [concept, data]
updated: 2026-12-18
---

# MongoDB

> A document database: records are JSON-like documents (BSON) in **collections**, with flexible fields, rich queries and indexes — no fixed schema, no joins by default.

## Why it matters
Some data is naturally a document — a conversation with its messages, a config, an event. Knowing when a document store fits (and when a relational one does) is a basic design skill.

## How it works
- `database → collection → document` (`{ _id, …fields }`).
- Queries: `db.messages.find({ conversationId: "…" }).sort({ at: 1 })`; aggregation pipelines for reports.
- Indexes on fields; `_id` always indexed.
- **Auth**: users in a database (often `admin`), with **roles** (`read`, `readWrite`, `readAnyDatabase`, `root`); connect with `authSource=admin`.
- **WiredTiger** storage engine with its own cache (`--wiredTigerCacheSizeGB`).
- Production uses **replica sets** (failover); a single node is a standalone.
- Tools: `mongosh`, Compass, `mongodump`/`mongorestore`.

## In our projects
- **pycraftcore** ships a MongoDB adapter: `MongoRepositoryFactory` behind the same `AsyncRepository` port as SQLite and PostgreSQL, and `MongoTtlIndex` to apply a time-to-live to a collection ([[pycraftcore - Use databases and SQL]]).
- **The homelab runs no MongoDB.** agent-runtime's conversations and Kitchen Atelier's recipes used to live there; both moved to PostgreSQL when the homelab was rebuilt, so one database engine is run, backed up and watched ([[Homelab data]], [[Homelab decisions]]).
- A conversation is still a document at heart: agent-runtime keeps each exchange's events in a `jsonb` column of PostgreSQL. That's the usual middle way: relational tables for what you query, a JSON column for the shape that varies.

## Check yourself
1. Why is a conversation a good fit for a document? What would you lose versus PostgreSQL?
> [!success]- Answer
> A conversation is read and written as a whole, its messages belong to it alone, and their fields vary (tool calls, metadata): one document holds it all in one read. Against PostgreSQL you'd lose a fixed schema enforced by the database, joins and constraints across tables, and transactional reports across conversations in plain SQL. A `jsonb` column gives most of the document's flexibility without leaving PostgreSQL.
2. What does `authSource=admin` mean in a connection string?
> [!success]- Answer
> The database where the user is defined and checked. Users created in `admin` need `authSource=admin` to connect, even when they then work in another database.

## Go further
- [MongoDB manual](https://www.mongodb.com/docs/manual/), [authorization](https://www.mongodb.com/docs/manual/core/authorization/).
- [Data modeling](https://www.mongodb.com/docs/manual/data-modeling/).
