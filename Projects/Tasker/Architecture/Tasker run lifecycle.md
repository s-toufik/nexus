---
type: architecture
project: "[[Tasker]]"
order: 1
tags: [tasker, architecture, messaging]
updated: 2026-12-08
---

# Tasker run lifecycle

> A run is a row in tasker-api and a message in Kafka. tasker-api writes both in one transaction, tasker-executor runs the graph and reports each block, and tasker-api folds the reports back into the row the page reads.

Back: [[Tasker]] · Next: [[Tasker access and cards]]

## From a click to a result
```text
 page: Run ─► POST /v1/tasks ─► RunRequests ─► PostgresRunQueue ─┬─► tasker.task_runs  (QUEUED)
 cron tick ─► ScheduleTicker ─► StartDueTasks ┘                  └─► tasker.outbox     (same transaction)
                                                                          │
                                                       OutboxRelay ◄──────┘
                                                            │  task.run.requested { graph, timeout, requested_at }
                                                            ▼
                                                     Kafka "tasks" (key: task id)
                                                            │
                                                            ▼
                         tasker-executor: ExecuteRun ─► GraphWalker ─► BlockExecutor ─► runners / cards
                                                            │
                               started, block.finished × n, │ finished
                                                            ▼
                                                   Kafka "task-runs" (key: run id)
                                                            │
                                                            ▼
                  tasker-api: RunProgressListener ─► RecordRunProgress ─► task_runs, run_blocks
                                                            │
 page: GET /v1/runs/{id} every 1.5 s ◄──────────────────────┘
```
1. **Request.** A use case checks the requester ([[Tasker access and cards]]), then `RunRequests` builds a `RunRequest`: a new `QUEUED` run, the graph with its cards sealed, the timeout.
2. **Store and announce, atomically.** `PostgresRunQueue` inserts the run and its `task.run.requested` event in one transaction ([[Transactional outbox]]).
3. **Publish.** `OutboxRelay` (pycraftcore) claims pending outbox rows (`FOR UPDATE SKIP LOCKED`), publishes them to `tasks`, marks them sent.
4. **Run.** The executor reads the order. Cancelled already, or older than `ORDER_EXPIRY_SECONDS`? It reports `finished` without starting. Otherwise `started`, then the graph walk, raced against the cancel signal and the timeout.
5. **Walk.** `GraphWalker` goes downstream from the trigger, one block at a time. A failed block fails the run; the blocks after it are `SKIPPED`, other branches still run.
6. **Report.** One `task.block.finished` per block (output over 256 KiB → a preview), then one `task.run.finished`.
7. **Record.** `RecordRunProgress` applies each report through `TaskRun`'s transitions; a report for a run already settled (cancelled meanwhile) is dropped.

## Statuses
```text
  QUEUED ──► RUNNING ──► SUCCEEDED
     │          │
     ├──────────┼──────► FAILED
     └──────────┴──────► CANCELLED
```
`TaskRun` owns the transitions: a settled run never moves again, whatever arrives late.

## Schedules
`ScheduleTicker` wakes every 30 s and asks `StartDueTasks` for the triggered tasks whose `next_run_at` has passed. To start one, `PostgresRunQueue` **claims** it: it moves `next_run_at` to the next occurrence *only if nobody moved it first* (a conditional `UPDATE`), in the same transaction as the run and its outbox row. Two tasker-api replicas can tick at once; only one wins each occurrence.

Pausing stops the planning; resuming plans the next occurrence **from now**, so a week-long pause doesn't fire a week of missed runs.

## Cancelling
```text
 POST /v1/runs/{id}/cancel ─┐
 POST /v1/…/{id}/invalidate ┴─► PostgresRunControls ─► run CANCELLED + outbox row (one transaction)
                                                                │
                                                     Kafka "task-controls" (every replica, own group)
                                                                │
                              ┌─────────────────────────────────┴───────────────────────┐
                    the replica running it:                                  every replica:
                    cancel signal wins the race,                             remembers it, so an order
                    run finishes CANCELLED                                   still in "tasks" is skipped
```
The run is `CANCELLED` in tasker-api at once; the executor's own `finished CANCELLED` arrives later and changes nothing.

## Housekeeping
Beside the HTTP server, tasker-api runs the relay, the progress listener, the ticker, `TaskRetention` (expired tasks after 24 h, runs after 30 days; hourly) and `OutboxRetention` (sent rows after 7 days; hourly). The executor runs two listeners: orders and cancellations.

## Edge cases
- **The executor is down.** Orders wait in `tasks`; runs stay `QUEUED`. When it's back, orders older than the expiry finish `FAILED` instead of running a day late.
- **An unreadable order** goes to `tasks.dlq`; an unreadable report to `task-runs.dlq`. The run stays where it was: cancel it.
- **The same order twice** (a relay retry after a lost acknowledgement): the executor may run it again, but tasker-api ignores reports for a run already settled, and its cards keep the same ids, so the consumer sends each once ([[Idempotent consumer]]).
- **A run longer than the timeout** finishes `FAILED` ("timed out"); `MAX_POLL_INTERVAL_SECONDS` must stay above the longest run, or Kafka thinks the executor died and hands the order to another replica.

## Check yourself
1. Why does `PostgresRunQueue` write the outbox row in the same transaction as the run?
> [!success]- Answer
> So both happen or neither does. Publishing after the commit loses the order if the process dies in between (a run stuck `QUEUED` forever); publishing before announces a run that may never be saved.
2. Two tasker-api replicas tick at the same second. Why does a scheduled task run once?
> [!success]- Answer
> Starting it means moving `next_run_at` with a conditional `UPDATE` (only if it still holds the value read). The first replica's update matches and commits with the run; the second matches no row and starts nothing.
3. A cancel arrives before the executor has even read the order. What happens?
> [!success]- Answer
> Every replica reads `task-controls` and remembers the cancellation. When the order arrives, `ExecuteRun` sees it's cancelled and reports `finished CANCELLED` without starting. tasker-api already shows `CANCELLED`.
4. Why key `tasks` by task id but `task-runs` by run id?
> [!success]- Answer
> Kafka orders messages within a key's partition. Keying orders by task keeps one task's runs in order; keying progress by run keeps each run's `started` → `block.finished` → `finished` in order, which is all `RecordRunProgress` needs.
