---
type: repository
project: "[[Notification service]]"
repo: notification-service
language: Python
status: active
tags: [repository, notification-service, python]
updated: 2026-12-08
---

# notification-service

> Sends notifications (email today) and tracks their delivery; asked for over Kafka, REST or MCP. FastAPI with an MCP server mounted beside it, hexagonal, same shape as [[tasker-api]].

## Layout
| Path | What it holds |
|---|---|
| `src/notification_service/domain/notification/` | `Notification` and its transitions, `NotificationRequest`, `NotificationContent`, `Recipients`, `RecipientPolicy`, `DeliveryReceipt`, `Channel` |
| `src/notification_service/application/` | ports, use cases (`RequestNotification`, `DispatchNotification`, `GetNotification`, `ListNotifications`, `RetryNotification`), `NotificationChannels` |
| `src/notification_service/adapter/inbound/` | `kafka/` (listener, reader), `mcp/` (`NotificationTools`) |
| `src/notification_service/adapter/outbound/` | PostgreSQL table, repository and queue with the outbox; `channel/smtp/` (renderer, channel, template); event mapper; outbox retention |
| `src/bootstrap/` | configuration, DI, `NotificationContainer`, the FastAPI app with the MCP server mounted |
| `devops/docker/`, `devops/helm/values.yml` | the image, and its chart values (port 8004, env, NetworkPolicy) |

## How it runs
`make run` serves REST and `/mcp` on `:8004`, with the outbox relay, the listener and outbox retention beside it ([[Notification service delivery]]).

## How it's released
Tag on `main` → image + chart → `apps.notificationService` in homelab-infra's `versions.yaml` → `make apply R=notification-service`. Until pycraftcore 7.2.0 is on PyPI, `[tool.uv.sources]` points at a local checkout.

## Knowledge it uses
[[Hexagonal architecture]] · [[Idempotent consumer]] · [[Transactional outbox]] · [[Retry and backoff]] · [[Kafka]] · [[Model Context Protocol]] · [[pycraftcore]]
