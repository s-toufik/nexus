---
type: concept
domain: Architecture
level: intermediate
tags: [concept, architecture, messaging]
updated: 2026-12-08
---

# Event-carried state transfer

> An event carries everything its readers need, not just an id to look up. The reader acts on the message alone, so it never calls the producer back, and the producer's outage doesn't stall it.

## Why it matters
With a bare-id event ("run 42 was requested"), every consumer calls the producer to learn what run 42 is. That's a call per event, a dependency on the producer being up, and a race: the data may have changed between the event and the look-up. Putting the state in the event removes all three, at the cost of bigger messages and copies of data in several places.

## How it works
```text
 reference-based:   producer ──"run 42"──► Kafka ──► consumer ──GET /runs/42──► producer   (call back)
 state-carrying:    producer ──{run 42, graph, timeout}──► Kafka ──► consumer               (done)
```
- **The event is a snapshot.** It says what was true when it was written; the reader acts on that version, even if the source changed since.
- **Size has a limit.** Kafka's default message limit is about 1 MB; big values go as a preview or a pointer.
- **Schemas matter more.** Readers depend on the event's shape, not an API: add fields, don't rename or remove them, version the `type` when you must.
- **Only what readers need.** Not the whole database row: secrets and data the reader shouldn't see stay out.

## In our projects
- [[Tasker]]: `task.run.requested` carries the whole sealed graph and the timeout, so [[tasker-executor]] never calls tasker-api; `task.block.finished` carries the block's output (over 256 KiB, a preview).
- A Notification card carries the whole message, recipients already addressed, so [[Notification service]] needs nothing else ([[Tasker access and cards]]).
- Chosen over reference-based events, which needed too many calls between services ([[Tasker decisions]]).

## Pitfalls we met
- **"The task changed, why did the run use the old graph?"** Because the order is a snapshot: a run uses the graph as it was when requested. That's the point, but it needs saying in the UI.
- **Large outputs.** An HTTP block can return megabytes; the executor truncates to a preview instead of failing the run on Kafka's message limit.

## Check yourself
1. A consumer needs one more field that's in the producer's database. Add it to the event, or have the consumer call the producer?
> [!success]- Answer
> Add it to the event, as a new optional field. A call back brings back the coupling and the race the pattern avoids; adding a field is backward compatible for every other reader.
2. What does a state-carrying event cost you?
> [!success]- Answer
> Bigger messages, copies of the same data in several services (which may be stale), and a shape that readers depend on, so it must evolve carefully.
3. Why does a run use the graph as it was when requested, even if the task was edited a second later?
> [!success]- Answer
> The order carries its own copy of the graph. The executor never reads the task, so the edit only affects the next run.

## Go further
- [Martin Fowler: What do you mean by "Event-Driven"?](https://martinfowler.com/articles/201701-event-driven.html)
- [CloudEvents specification](https://cloudevents.io/)
