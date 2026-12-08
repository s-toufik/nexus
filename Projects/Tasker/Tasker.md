---
type: project
status: active
started: 2026-12-08
repos: [tasker-api, tasker-executor]
tags: [project, tasker, python, homelab]
updated: 2026-12-08
---

# Tasker

> The service behind [[Homelab UI]]'s Tasker pages: **tasker-api** stores workflows and tasks with their owner, schedules them and follows their runs; **tasker-executor** runs any graph it is given, block by block, and knows nothing about users. They talk only through Kafka, and every event carries everything its reader needs.

## In one picture
![[Tasker.canvas]]

## Why it exists
- **Runs that outlive the browser tab.** Tasker used to run graphs in the page: closing the tab killed the run, and nothing could run on a schedule ([[Homelab UI decisions]]).
- **Blocks the browser shouldn't run.** Python code in a sandbox, an agent with tool approval, an email: each needs the server, not a user's tab.
- **A real event-driven system to learn from.** Two services, four topics, an outbox, idempotent consumers, cancellation across replicas: the patterns companies use, small enough to read in an afternoon.

## What it does
- **Workflows and favourites** — save the graphs you draw, reuse configured blocks.
- **Tasks** — run a graph now; the task is kept 24 h, its runs 30 days. Rerun, change, invalidate or delete it.
- **Triggered tasks** — run a graph on a cron schedule in a timezone; pause, resume, run now.
- **Runs** — `QUEUED → RUNNING → SUCCEEDED | FAILED | CANCELLED`, with a result per block; cancel one while it runs.
- **Blocks** — trigger, HTTP, Python code (sandboxed), transform, agent (A2A), group, output, and **cards**: blocks the executor only publishes, such as `notification`, which [[Notification service]] sends.
- **Admin view** — every owner's tasks and runs; admins pause, invalidate, delete and cancel, never run or edit.

## How it's built
| Part | Repository | Role |
|---|---|---|
| The API | [[tasker-api]] | FastAPI, hexagonal; owns the `tasker` schema's rows; the only service that knows users |
| The engine | [[tasker-executor]] | Kafka in, Kafka out; runs graphs, publishes cards; health endpoints only |
| Storage | PostgreSQL, schema `tasker` in `homelab` | workflows, favourites, tasks, triggered tasks, runs, block results, outbox ([[Homelab data]]) |
| Messaging | Kafka topics `tasks`, `task-controls`, `task-runs`, `notifications` (+ `.dlq`) | [[Event-carried state transfer]] |
| Shared code | [[pycraftcore]] 7.2 | `messaging`, `outbox`, `a2a`, the gateway identity middleware |
| Served to the browser | [[Homelab UI]]'s Tasker pages, through `/api/tasker/v1/…` | [[Homelab UI Tasker]] |
| Deployed by | [[Homelab deployment]] | tag → image + chart → `versions.yaml` → `make apply R=tasker-api` / `R=tasker-executor` |

## Read it in this order
1. [[Tasker run lifecycle]] — how a run goes from a click (or a cron tick) to a result, and how it's cancelled.
2. [[Tasker access and cards]] — who may do what, and how a notification block reaches the right person without the executor knowing who that is.

Then [[Tasker decisions]] and [[Tasker guides]].

## Knowledge it uses
[[Event-carried state transfer]] · [[Transactional outbox]] · [[Idempotent consumer]] · [[Kafka]] · [[Hexagonal architecture]] · [[Dependency injection]] · [[Forward authentication]] · [[Agent2Agent protocol]] · [[AI agents and sandboxing]] · [[asyncio]] · [[pycraftcore]]

## Where it stands (2026-12-08)
- **0.1.0, built, not yet released or deployed** (both services): released together with pycraftcore 7.2.0, homelab-ui 2.11.0 and agent-toolbox 1.4.0. The move off PostgREST is a once-only scenario in homelab-infra's DevOps guide ([[Homelab decisions]]).
- **Workflows saved before** keep their JavaScript code blocks: Code is Python now, so those scripts need rewriting.
- **Next:** see the [[Log]].
