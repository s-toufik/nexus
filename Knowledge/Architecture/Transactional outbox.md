---
type: concept
domain: Architecture
level: intermediate
tags: [concept, architecture, messaging]
updated: 2026-12-08
---

# Transactional outbox

> Write the event into an `outbox` table in the same database transaction as the data it describes; a relay publishes it to the broker afterwards. The data and the event then exist together or not at all.

## Why it matters
A service that saves a row and publishes an event does two writes to two systems. Publish after the commit and a crash in between loses the event; publish before and a failed commit announces something that never happened. Distributed transactions across a database and Kafka are slow and rarely available. The outbox turns it into one local transaction plus a retrying publisher.

## How it works
```text
 use case ──► BEGIN; INSERT task_runs; INSERT outbox (PENDING); COMMIT
                                                   │
 relay ──► SELECT … FROM outbox WHERE PENDING ORDER BY id FOR UPDATE SKIP LOCKED LIMIT n
       ──► publish each to Kafka ──► UPDATE outbox SET published ──► COMMIT
```
- **At least once.** The relay may publish, then crash before marking the row: the event goes out again. Readers must be idempotent ([[Idempotent consumer]]).
- **`FOR UPDATE SKIP LOCKED`** lets several relays (several replicas) share the table without publishing the same row at once.
- **Order** holds per key if the relay publishes rows in insertion order.
- **Housekeeping:** published rows are deleted after a while, or the table only grows.
- The other way to do it is change-data-capture (Debezium reads the database's log): no polling, but another system to run.

## In our projects
- [[pycraftcore]] 7.2's `outbox` module: write the event with your data in `repository.transaction()`, and `OutboxRelay` publishes it through the `messaging` publisher.
- [[tasker-api]]: run orders and cancellations (`tasker.outbox`), purged after 7 days ([[Tasker run lifecycle]]).
- [[notification-service]]: notifications asked for over REST or MCP (`notification.outbox`) ([[Notification service delivery]]).

## Pitfalls we met
- **"Published" isn't "processed".** A row marked published only means Kafka accepted it; a run can still sit `QUEUED` if no executor reads the topic.

## Check yourself
1. The service commits the run, then crashes before the relay runs. What happens to the order?
> [!success]- Answer
> Nothing is lost: the outbox row is committed with the run. When the service (or another replica) is back, its relay finds the row still pending and publishes it.
2. Why must consumers of outbox events be idempotent?
> [!success]- Answer
> The relay can publish a row and die before marking it published; the next relay publishes it again. The outbox gives at-least-once delivery, never exactly-once.
3. Two replicas run the relay. What stops them from publishing the same row twice at the same moment?
> [!success]- Answer
> `FOR UPDATE SKIP LOCKED`: the first replica locks the rows it claimed; the second skips locked rows and takes others.

## Go further
- [microservices.io: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [PostgreSQL: SELECT … FOR UPDATE SKIP LOCKED](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
