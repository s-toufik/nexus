---
type: project
status: active
started: 2026-12-08
repos: [tasker-service]
tags: [project, tasker, python, homelab]
updated: 2026-12-20
---

# Tasker

> The service behind [[Homelab UI]]'s Tasker pages: **tasker-service** stores the workflows you draw with their owner, starts their runs by hand or on a schedule, and runs them itself: run workers claim queued runs from PostgreSQL, walk the cards wave by wave and record every step. A Notification card becomes a Kafka event that [[Notification service]] delivers.

## In one picture
![[Tasker.canvas]]

## Why it exists
- **Runs that outlive the browser tab.** Tasker used to run graphs in the page: closing the tab killed the run, and nothing could run on a schedule ([[Homelab UI decisions]]).
- **Cards the browser shouldn't run.** Python code in a sandbox, an agent over A2A, a Slack message: each needs the server, not a user's tab.
- **A worker queue done properly.** Claims with `SKIP LOCKED`, leases renewed while a run walks, a reaper for lost workers, an outbox for the one event that leaves: the patterns a job system needs, small enough to read in an afternoon.

## What it does
- **Workflows** — a graph of cards with exactly one Trigger card: `manual`, or `schedule` with a cron and a timezone. `ACTIVE → PAUSED → ARCHIVED`; every save is a new version. An unfinished workflow is saved with its `problems`.
- **Runs** — run a saved workflow now, or a draft without saving it. `QUEUED → RUNNING → SUCCEEDED | FAILED | CANCELLED`, one step per card (by card path inside groups and loops); cancel one while it runs. Kept 30 days, even after the workflow is deleted.
- **Cards** — one model, `Card`, with one subclass per kind: trigger, HTTP, Python code (sandboxed), transform, condition, delay, notification, for each, group, output. An agent is called with an HTTP card ([[Tasker - Call an agent from a workflow]]). The catalog at `GET /v1/cards` describes every kind, and the UI builds its palette, forms and ports from it.
- **Favourites** — keep a configured card to reuse it.
- **Admin view** — one owner at a time: their workflows and runs. Admins pause, resume, archive, delete and cancel; they never edit or run someone else's workflow.

## How it's built
| Part | Repository | Role |
|---|---|---|
| The service | [[tasker-service]] | FastAPI, hexagonal; REST, scheduler, run workers and outbox relay in every replica |
| The sandbox | the same image, a second container in the pod | runs Code cards on `127.0.0.1:8090`, no secrets, read-only file system |
| Storage | PostgreSQL, schema `tasker` in its own database `tasker_service` | workflows, schedules, favourite cards, runs, run steps, outbox ([[Homelab data]]) |
| Messaging | Kafka topic `notifications` | written through the outbox, read by [[Notification service]] ([[Event-carried state transfer]]) |
| Shared code | [[pycraftcore]] | `work_queue`, `scheduling`, `dag`, `templating`, `outbox`, `messaging`, `migration`, the remote sandbox, the bearer token middleware and client credentials |
| Served to the browser | [[Homelab UI]]'s Tasker pages, through `/api/tasker/v1/…` with a token carrying the role `app:tasker` | [[Homelab UI Tasker]] |
| Deployed by | [[Homelab deployment]] | tag → image + chart → promote pull request in homelab-infra → Argo CD |

## Read it in this order
1. [[Tasker run lifecycle]] — how a run goes from a click (or a cron tick) to a result, and how it's cancelled.
2. [[Tasker access and cards]] — who may do what, how a card is built from the catalog, and how a Notification card leaves.

Then [[Tasker decisions]] and [[Tasker guides]].

## Drawings
In `Excalidraw/`, to open with the Excalidraw plugin:
- [[Tasker service - Pods, what they own and who they talk to.excalidraw|Pods, what they own and who they talk to]]
- [[Tasker service - Domain, application and adapters.excalidraw|Domain, application and adapters]]
- [[Tasker service - Card models, Base and Specific.excalidraw|Card models, Base and Specific]]
- [[Tasker service - Tables and topics.excalidraw|Tables and topics]]
- [[Tasker service - Run a workflow, step by step.excalidraw|Run a workflow, step by step]]
- [[Tasker service - Schedule, pause and cancel.excalidraw|Schedule, pause and cancel]]
- [[Tasker service - Call an agent with the HTTP card.excalidraw|Call an agent with the HTTP card]]

## Knowledge it uses
[[Transactional outbox]] · [[Idempotent consumer]] · [[Event-carried state transfer]] · [[Kafka]] · [[Hexagonal architecture]] · [[Dependency injection]] · [[Access tokens and resource servers]] · [[Agent2Agent protocol]] · [[AI agents and sandboxing]] · [[asyncio]] · [[pycraftcore]]

## Where it stands (2026-12-20)
- **Deployed:** 3.0.2, the version in homelab-infra's `gitops/releases/tasker-service.yaml`, built on app chart 1.0.1. The README was rewritten for 3.x on 2026-12-20.
- **3.0.0:** its own database `tasker_service`, one migration (`001_create_tasker_schema.sql`, run by the chart's PreSync Job), Keycloak tokens instead of the gateway's headers, SCRAM on Kafka, and a token of its own on HTTP calls to in-cluster services, so its cards can call the agents ([[Tasker access and cards]]).
- The Agent card is gone since 2.0.0: an HTTP card calls an agent with A2A's `SendMessage`, which also lets it pick the agent's model ([[Tasker decisions]]). An HTTP card may wait 600 seconds, and fills a JSON body's placeholders escaped.
- **Next:** see the [[Log]].
