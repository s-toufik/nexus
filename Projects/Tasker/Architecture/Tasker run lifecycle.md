---
type: architecture
project: "[[Tasker]]"
order: 1
tags: [tasker, architecture, queue]
updated: 2026-12-11
---

# Tasker run lifecycle

> A run is a row in `tasker.runs`. Starting one writes the row `QUEUED` with a snapshot of the cards; a run worker in any replica claims it with a lease, walks the cards wave by wave and records every step; the page reads the row and its steps. Kafka only carries the notifications that leave.

Back: [[Tasker]] · Next: [[Tasker access and cards]]

## From a click to a result
```text
 page: Run ─► POST /v1/workflows/{id}/runs ─► RunWorkflow ─┐
 page: Run (unsaved) ─► POST /v1/runs ─► RunDraft ─────────┼─► tasker.runs  QUEUED  (snapshot of the cards)
 cron tick ─► StartDueRuns ─► ScheduleBook.fire ───────────┘
                                   │
 RunWorker ─► PostgresWorkQueue.claim  (FOR UPDATE SKIP LOCKED, lease 30 s) ─► RUNNING
                                   │
                        ExecuteRun races three things
                          walk     CardGraphRunner ─► RunPlanner: next wave ─► its cards at once
                          watch    every 1 s: cancel asked?  every 10 s: renew the lease
                          timeout  RUN_TIMEOUT_SECONDS
                                   │
                        settle ─► SUCCEEDED · FAILED · CANCELLED  (only if still RUNNING)
                                   │
 page: GET /v1/runs/{id} every 1.5 s ◄── runs + run_steps
```
1. **Queued with a snapshot.** The run keeps the cards as they were when it started: revising the workflow later doesn't change a run already queued. A draft run has no workflow at all.
2. **Claimed once.** `SKIP LOCKED` lets every replica's workers ask at the same time; each run goes to one worker, which takes a lease on it.
3. **Walked in waves.** `RunPlanner` returns the cards whose feeders have all settled and at least one fed them through an active port; the runner runs them at once and records a step for each. A card on a branch nobody took, or after a failed card, is `SKIPPED`.
4. **Nested by card path.** A group runs its inner graph, a for-each runs it once per item (at most 100, in order); their steps are named `group/inner`, `each[2]/inner`.
5. **Settled once.** The final status is written only if the row is still `RUNNING`, so a late cancel and the worker's own result never overwrite each other.

## Schedules
A workflow whose Trigger card says `schedule` has a row in `tasker.schedules` with its cron, timezone and `next_run_at`. Every replica's ticker wakes every 30 s and asks `StartDueRuns` for due schedules. `ScheduleBook.fire` moves `next_run_at` and inserts the run **in one transaction, only if `next_run_at` is still what it read**: two replicas ticking together start one run, not two. Pausing disarms the schedule (`next_run_at` empty); resuming plans the next run from now, never the ones missed. A workflow that stopped being runnable is disarmed instead of run.

## Cancelling
```text
POST /v1/runs/{id}/cancel ─► CancelRun ─► RunCanceller
     QUEUED   ─► CANCELLED at once
     RUNNING  ─► cancel_requested_at = now ─► its worker's watch sees it within 1 s
                 ─► the walk stops, running steps CANCELLED, run CANCELLED
```
Archiving or deleting a workflow cancels its queued and running runs the same way. A deleted workflow's past runs stay: `runs` has no foreign key to `workflows`.

## Background work
`TaskerContainer.boot()` starts, in every replica: the outbox relay, the schedule ticker, `RUN_WORKERS` run workers, the lease reaper (`ReapLostRuns`: a run whose lease expired is `FAILED`, its worker gone) and two retention jobs (runs after 30 days, published outbox rows after 7). All of them are pycraftcore `PeriodicJob`s or the work queue's own loop.

## Edge cases
- **A replica dies mid-run:** its lease stops being renewed; the reaper fails the run. It is never run twice: a run with side effects (an email, a POST) must not repeat on its own. Run it again by hand.
- **The run passes `RUN_TIMEOUT_SECONDS`:** the walk stops, the run is `FAILED` with the timeout as its error.
- **Kafka is down when a Notification card runs:** the card writes an outbox row in PostgreSQL and succeeds; the relay publishes when Kafka is back ([[Transactional outbox]]).

## Check yourself
1. Why can two replicas run workers against the same table without a run being walked twice?
> [!success]- Answer
> `claim` locks the row it takes with `FOR UPDATE SKIP LOCKED`: another worker skips locked rows instead of waiting, and the claim moves the run to `RUNNING` with a lease in the same transaction, so nobody else sees it as queued.

2. Two replicas tick at the same second. Why does a scheduled workflow run once?
> [!success]- Answer
> `fire` updates the schedule only `WHERE next_run_at` still equals what the replica read, and inserts the run in the same transaction. The second replica's update matches no row, so its run is rolled back with it.

3. A worker's pod is killed while a run waits on a slow HTTP call. What does the page show, and why isn't the run picked up again?
> [!success]- Answer
> `RUNNING` until the lease expires (30 s), then `FAILED` by the reaper. Retrying it automatically could repeat side effects the cards already caused, so a lost run fails and its owner decides.

4. Why does a run keep a snapshot of the cards instead of pointing at the workflow?
> [!success]- Answer
> The workflow can be revised, archived or deleted while the run waits or after it finished; the snapshot keeps what actually ran readable, and lets draft runs work the same way without a workflow.
