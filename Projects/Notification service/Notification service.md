---
type: project
status: active
started: 2026-12-08
repos: [notification-service]
tags: [project, notification-service, python, homelab]
updated: 2026-12-18
---

# Notification service

> Delivers the homelab's notifications and keeps track of each one. They are asked for on the `notifications` Kafka topic (Tasker's Notification cards today); each names a channel, Slack or email, and optionally a target in it. Every notification is a row with a status you can follow and, when it failed, send again.

## In one picture
![[Notification service.canvas]]

## Why it exists
- **One place that sends.** Tasker, a future job, an agent: none of them should hold a Slack token, an SMTP password or retry logic of its own.
- **Delivery you can see.** A notification that failed says why and can be retried from the Events page, instead of vanishing in a log.
- **Channels by configuration.** Another Slack workspace, mail server or set of allowed targets is a connector and a channel entry in YAML; a new kind of channel is one model, one connector and one line in the factory.

## What it does
- **Consumes** `notification.requested` events from `notifications`, each carrying the whole message ([[Event-carried state transfer]]); unreadable ones go to `notifications.dlq`.
- **Stores** each one under the id its producer chose, once ([[Idempotent consumer]]).
- **Delivers** through its channel: `slack` posts with a bot token (`chat.postMessage`), `email` sends over SMTP with Markdown rendered to HTML beside the text. A channel only posts to the targets it allows.
- **Tracks** `PENDING → SENDING → SENT`, or `FAILED` with the reason; rate limits and server errors are retried with back-off ([[Retry and backoff]]).
- **REST** (`/api/notifications/v1/…`): your notifications, one with its body, retry a failed one. Nothing is sent over REST.

## How it's built
| Part | Repository | Role |
|---|---|---|
| The service | [[notification-service]] | FastAPI, hexagonal; Kafka intake, delivery workers and REST in every replica |
| Storage | PostgreSQL, schema `notification` in its own database `notification_service` | `notifications`, also the delivery queue ([[Homelab data]]) |
| Messaging | Kafka `notifications` (+ `.dlq`), as the SCRAM user `notification-service` | [[Kafka]] |
| Channels | Slack Web API over HTTPS; SMTP on 465/587 | the bot token and SMTP account in OpenBao at `apps/notification-service` |
| Shared code | [[pycraftcore]] | `chat` (Slack), `mail` (SMTP), `work_queue`, `scheduling`, `messaging`, `migration`, the bearer token middleware |
| Seen in | [[Homelab UI]]'s Tasker Events page | list, retry |
| Deployed by | [[Homelab deployment]] | tag → image + chart → promote pull request in homelab-infra → Argo CD |

## Read it in this order
1. [[Notification service delivery]] — how an event becomes one Slack message or email, never two, and what happens when the channel says no.

Then [[Notification service decisions]] and [[Notification service guides]].

## Drawings
- [[Notification service - Consume, store and send.excalidraw|Consume, store and send]], in `Excalidraw/`.

## Knowledge it uses
[[Idempotent consumer]] · [[Event-carried state transfer]] · [[Retry and backoff]] · [[Kafka]] · [[Access tokens and resource servers]] · [[Hexagonal architecture]] · [[pycraftcore]]

## Where it stands (2026-12-18)
- **Deployed:** 1.0.1, the version in homelab-infra's `gitops/releases/notification-service.yaml`; 1.0.2, the same code built on app chart 1.0.1, is tagged. It sends once the Slack token and SMTP account are stored with `make secret-set SECRET=apps/notification-service` ([[Homelab - Manage secrets]]).
- **1.0.0:** its own database, one migration (`001_create_notification_schema.sql`, run by the chart's PreSync Job), Keycloak tokens on REST, SCRAM on Kafka.
- The MCP server and the REST send of 0.1.0 are gone; an agent-facing way to notify will be designed later.
- **Next:** see the [[Log]].
