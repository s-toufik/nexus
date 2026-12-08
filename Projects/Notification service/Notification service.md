---
type: project
status: active
started: 2026-12-08
repos: [notification-service]
tags: [project, notification-service, python, homelab]
updated: 2026-12-08
---

# Notification service

> Sends the homelab's notifications and keeps track of each one: asked for on the `notifications` Kafka topic (Tasker's Notification blocks), through a REST API behind the gateway, or by an agent over MCP. Email is the channel today; every notification is a row with a status you can follow.

## In one picture
![[Notification service.canvas]]

## Why it exists
- **One place that sends.** Tasker, an agent, a future job: none of them should hold SMTP credentials or retry logic of its own.
- **Delivery you can see.** A notification that failed says why and can be retried from the Events page, instead of vanishing in a log.
- **A consumer done properly.** Idempotent by id, retries with back-off, a dead-letter topic, a recipient allowlist: the habits any Kafka consumer needs.

## What it does
- **Consumes** `notification.requested` events from `notifications`, each carrying the whole message ([[Event-carried state transfer]]).
- **Sends** email over SMTP: Markdown rendered to HTML beside the plain text; raw HTML shown, never run.
- **Tracks** `PENDING → SENDING → SENT`, or `RETRYING` and `FAILED` with the reason.
- **REST** (`/api/notifications/v1/…`): your notifications, one with its body, queue one, retry a failed one.
- **MCP** (for [[Agent toolbox]], as `notification_*`): `status`, `recent`, and `send` only when `mcp.notification.write` is on.

## How it's built
| Part | Repository | Role |
|---|---|---|
| The service | [[notification-service]] | FastAPI + MCP server, hexagonal |
| Storage | PostgreSQL, schema `notification` in `homelab` | `notifications` and `outbox` ([[Homelab data]]) |
| Messaging | Kafka `notifications` (+ `.dlq`) | [[Kafka]] |
| Channel | SMTP, ports 465/587 out | the account in Secret `notification-smtp` |
| Shared code | [[pycraftcore]] 7.2 | `messaging`, `outbox`, the `mail` connector, the gateway identity middleware |
| Seen in | [[Homelab UI]]'s Tasker Events page | list, retry |
| Deployed by | [[Homelab deployment]] | tag → image + chart → `versions.yaml` → `make apply R=notification-service` |

## Read it in this order
1. [[Notification service delivery]] — how a request becomes one email, never two, and what happens when SMTP says no.

Then [[Notification service decisions]] and [[Notification service guides]].

## Knowledge it uses
[[Idempotent consumer]] · [[Transactional outbox]] · [[Event-carried state transfer]] · [[Retry and backoff]] · [[Kafka]] · [[Model Context Protocol]] · [[Forward authentication]] · [[Hexagonal architecture]] · [[pycraftcore]]

## Where it stands (2026-12-08)
- **0.1.0, built, not yet released or deployed.** Needs the `notification-smtp` Secret typed on the server before it can send.
- **Next:** see the [[Log]].
