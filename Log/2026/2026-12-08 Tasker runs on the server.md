---
type: log
date: 2026-12-08
projects: ["[[Tasker]]", "[[Notification service]]", "[[Homelab]]", "[[Homelab UI]]", "[[Agent toolbox]]", "[[Agent runtime]]", "[[pycraftcore]]"]
tags: [log, tasker, kafka, notifications]
---

# 2026-12-08 Tasker runs on the server

## What we did
- **Two new projects.** [[Tasker]]: tasker-api (owners, workflows, tasks kept 24 h, cron-scheduled triggered tasks, runs) and tasker-executor (graphs only, user-blind), joined by Kafka `tasks`, `task-controls` and `task-runs`. [[Notification service]]: email notifications asked for over Kafka, REST or MCP, each with a status you can follow and retry.
- **Events carry their whole body** ([[Event-carried state transfer]]): the first design's reference events were dropped, too many calls between services. Rows and events are written together through an outbox ([[Transactional outbox]]); every consumer is idempotent ([[Idempotent consumer]]).
- **Cards.** The executor publishes blocks it doesn't run (`notification`) to their topic with an id derived from task, run and block; tasker-api seals the owner's address into the card before the run leaves ([[Tasker access and cards]]).
- **Admin view.** `/v1/admin/*` and an Admin tab: every owner's tasks and runs; admins pause, invalidate, delete and cancel, never run or edit ([[Tasker decisions]]).
- **[[pycraftcore]] 7.2.0:** `messaging`, `outbox`, `a2a`, the gateway identity middleware, broker and mail connectors.
- **[[Agent runtime]] 2.4.7** asks its peers through pycraftcore's `a2a`; **[[Agent toolbox]] 1.4.0** republishes the notification tools as `notification_*` for the observation scope.
- **[[Homelab UI]] 2.11.0:** runs happen on the server, followed every 1.5 s; Tasks, Events and Admin tabs; Agent and Notification blocks; Code blocks are Python ([[Homelab UI Tasker]]).
- **[[Homelab]]:** migrations `013`–`015`, roles `tasker_api` and `notification_service`, Caddy routes, NetworkPolicies, Secrets; the Tasker PostgREST goes, `postgrest-issues` stays ([[Homelab decisions]]). The Data path, the tours, the security and roles notes now use the issue reports as the RLS example.

## Next
- [ ] Publish pycraftcore 7.2.0, drop the local `uv` sources in the services, then tag tasker-api, tasker-executor, notification-service 0.1.0, homelab-ui 2.11.0, agent-toolbox 1.4.0, agent-runtime 2.4.7.
- [ ] Run homelab-infra's DevOps guide scenario "Move Tasker from PostgREST to tasker-api" on the server, with the `notification-smtp` Secret typed.
- [ ] Rewrite any saved workflow's JavaScript code blocks in Python.
- [ ] Retake [[Homelab UI page - Tasker]]'s screenshot with the new tabs and blocks.
