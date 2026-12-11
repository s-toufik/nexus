---
type: concept
domain: Architecture
level: intermediate
tags: [concept, architecture, messaging]
updated: 2026-12-11
---

# Idempotent consumer

> A consumer that gives the same result whether a message arrives once or five times. Brokers deliver at least once, so every consumer that does something visible must be one.

## Why it matters
Kafka redelivers after a consumer crash or a rebalance; an outbox relay republishes after a lost acknowledgement; a producer retries after a timeout. Without idempotence, each of those is a second email, a second charge, a second run. Exactly-once delivery end to end doesn't exist once a side effect (an SMTP call, an HTTP request) is involved: you make the effect safe to repeat instead.

## How it works
```text
 message (id) ──► INSERT … ON CONFLICT (id) DO NOTHING ──► already done? skip ──► do it ──► record done
```
- **A stable id from the producer**, the same on every retry: derived from what caused it (a UUIDv5 of task, run and block), not a fresh random one per send.
- **Remember it where the effect is recorded:** the row the work writes, keyed by that id, in the same database.
- **Check the state, not just presence:** a row that exists but isn't finished may need the work resumed.
- **Natural idempotence** where you can: "set status to SENT" is safe to repeat; "add 1" isn't.
- Kafka's idempotent producer and transactions stop duplicates *inside Kafka*; they don't cover your database or an email.

## In our projects
- [[Notification service]]: the event's `subject` is the notification id; `INSERT … ON CONFLICT (id) DO NOTHING`, so only the first copy is ever queued for delivery ([[Notification service delivery]]).
- [[tasker-service]] gives each Notification card's request `uuid5(run id/card path)`: a replayed event is one notification; a new run is a new one ([[Tasker access and cards]]).
- [[tasker-service]] settles a run only if it is still `RUNNING`, so a late cancel and the worker's own result never both count ([[Tasker run lifecycle]]).

## Pitfalls we met
- **Random ids per send** defeat the whole thing: the retry looks like a new message. The id must come from the cause.

## Check yourself
1. Why can't Kafka's exactly-once setting guarantee one email per notification?
> [!success]- Answer
> It covers reading and writing Kafka topics. Sending the email is outside Kafka: the consumer can send, then crash before committing its offset, and the message is read again. Only the consumer's own check (has this id been sent?) prevents the second email.
2. A producer generates a fresh UUID each time it retries. What breaks?
> [!success]- Answer
> Each retry looks like a different notification, so the consumer stores and sends each one. The id must be derived from what caused the message, so a retry carries the same id.
3. Where should the "already processed" record live?
> [!success]- Answer
> In the same database, ideally the same row, as the work's result, written in the same transaction, so "done" and "recorded as done" can't disagree.

## Go further
- [microservices.io: Idempotent consumer](https://microservices.io/patterns/communication-style/idempotent-consumer.html)
- [Kafka: message delivery semantics](https://kafka.apache.org/documentation/#semantics)
