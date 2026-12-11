---
type: repository
project: "[[Notification service]]"
repo: notification-service
language: Python
status: active
tags: [repository, notification-service, python]
updated: 2026-12-11
---

# notification-service

> Delivers the notifications asked for on Kafka through configured channels (Slack and email today) and tracks each one. FastAPI, hexagonal, same shape as [[tasker-service]].

## Layout
| Path | What it holds |
|---|---|
| `src/notification_service/domain/model/` | `notification/` (`Notification` and its transitions, `NotificationRequest`, `NotificationContent`, `DeliveryReceipt`, `BodyFormat`), `channel/` (`Channel`, `SlackChannel`, `EmailChannel`) |
| `src/notification_service/application/` | ports (`NotificationRepository`, `NotificationConnector`, `Clock`, `Sleeper`), `NotificationChannels`, use cases (`ReceiveNotification`, `DeliverNotification`, `ReapInterruptedDeliveries`, `GetNotification`, `ListNotifications`, `RetryNotification`) |
| `src/notification_service/adapter/inbound/` | `kafka/` (listener, reader), `worker/` (`DeliveryWorker`) |
| `src/notification_service/adapter/outbound/` | PostgreSQL repository and row mapper; `connector/chat/` and `connector/mail/` over pycraftcore's `ChatClient` and `MailClient`; clock |
| `src/bootstrap/` | configuration, DI (`ChannelFactory` with `CHANNEL_KINDS`), `NotificationContainer`, the FastAPI app |
| `devops/docker/`, `devops/helm/values.yml` | the image, and its chart values (port 8004, env, NetworkPolicy) |

## How it runs
`make run` serves REST on `:8004`, with the Kafka intake, `DELIVERY_WORKERS` delivery workers and the lease reaper beside it ([[Notification service delivery]]).

## How it's released
Tag on `main` → image + chart → `apps.notificationService` in homelab-infra's `versions.yaml` → `make apply R=notification-service`. Until pycraftcore 8.0.0 is on PyPI, `[tool.uv.sources]` points at a local checkout.

## Knowledge it uses
[[Hexagonal architecture]] · [[Idempotent consumer]] · [[Retry and backoff]] · [[Kafka]] · [[pycraftcore]]
