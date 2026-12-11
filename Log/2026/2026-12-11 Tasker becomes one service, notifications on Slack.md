---
type: log
date: 2026-12-11
projects: ["[[Tasker]]", "[[Notification service]]", "[[Homelab]]", "[[Homelab UI]]", "[[pycraftcore]]"]
tags: [log, tasker, notifications, queue]
---

# 2026-12-11 Tasker becomes one service, notifications on Slack

## What we did
- **[[Tasker]] is one service.** tasker-service 1.0.0 replaces tasker-api and tasker-executor, which were never deployed. Runs wait in PostgreSQL: run workers claim them with `SKIP LOCKED` and a lease, walk the cards wave by wave and record every step; a lost worker's run is failed, never re-run. Only notifications leave, through the outbox to Kafka `notifications` ([[Tasker run lifecycle]], [[Tasker decisions]]).
- **Cards.** One `Card` model with a subclass per kind (trigger, HTTP, code, transform, condition, delay, agent, notification, for each, group, output); `GET /v1/cards` publishes the catalog. Tasks and triggered tasks are gone: a workflow's Trigger card says manual or schedule; workflows are active, paused or archived, and versioned ([[Tasker access and cards]]).
- **Admins stop and remove.** They pause, resume, archive and delete any workflow and cancel any run; they never edit or run someone else's.
- **[[Notification service]] 0.2.0:** two channels, Slack and email, declared in configuration (kind, connector, default and allowed targets); Kafka is the only door in; delivery workers drain a PostgreSQL queue. The MCP server and REST send are removed ([[Notification service delivery]], [[Notification service - Add a channel]]).
- **[[Homelab UI]] 2.12.0:** the palette, forms and ports come from the catalog; a Workflows tab replaces Tasks; Admin shares its table. 2.11.0 was never released ([[Homelab UI Tasker]]).
- **[[pycraftcore]] 8.0.0** (7.2.0 and 7.3.0 never published): `chat` (Slack), `mail` (SMTP), `work_queue`, `scheduling`, `dag`, `templating`, the remote code sandbox. The configuration models are plain dataclasses now, without pydantic; the loader's schema refuses unknown keys in every connector, operation and server, hence the major version ([[pycraftcore decisions]]).
- **[[Homelab]]:** migrations `013`–`015` rewritten before they ever ran (hand-off from PostgREST, tasker-service tables with blocks converted to cards, the notification queue); role `tasker_service`; Secret `notification-slack`; one tasker-service release instead of two ([[Homelab decisions]]).
- **Drawings** in each project's `Excalidraw/` folder: tasker-service (pods, layers, card models, tables and topics, run, schedule and cancel), the Workflows page, notification-service.
- **Deferred:** a Slack MCP server for the agents and "agent pulse" will be designed later.

## Next
Replaces the Next list of [[2026-12-08 Tasker runs on the server]].
- [ ] Publish pycraftcore 8.0.0, drop the local `uv` sources in tasker-service and notification-service, then tag tasker-service 1.0.0, notification-service 0.2.0, homelab-ui 2.12.0 and agent-runtime 2.4.7.
- [ ] Create the Slack app (bot scope `chat:write`), invite it to `#alerts`, type the `notification-slack` and `notification-smtp` Secrets.
- [ ] Run homelab-infra's DevOps guide scenario "Move Tasker from PostgREST to tasker-service (once)" on the server.
- [ ] Rewrite any saved workflow's JavaScript code cards in Python.
- [ ] Retake [[Homelab UI page - Tasker]]'s screenshot with the new tabs and cards.
