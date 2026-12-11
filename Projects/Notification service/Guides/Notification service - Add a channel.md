---
type: guide
project: "[[Notification service]]"
tags: [guide, notification-service]
updated: 2026-12-11
---

# Notification service - Add a channel

> Add a channel notifications can be sent on: another of a kind that exists (configuration only), or a new kind (code in pycraftcore and notification-service).

**Where:** on your Mac, in `notification-service` (and `pycraftcore` for a new kind) · **All guides:** [[Notification service guides]]

## A. Another channel of a known kind
Example: a second Slack workspace, `ops`.
1. In `config/<APP_ENV>/connector/chat.yml`, add a connector `slack_ops` (type `chat`, engine `slack`, its own token variable `SLACK_OPS_BOT_TOKEN`).
2. In `config/<APP_ENV>/server/asgi.yml`, under `parameters.channels`, add `ops: {kind: slack, connector: slack_ops, default_target: '#ops', allowed_targets: '#ops'}`.
3. Add the variables to `.env.example` and `devops/helm/values.yml`; the token comes from a Secret ([[Homelab - Manage secrets]]).
4. Add `ops` to tasker-service's `NOTIFICATION_CHANNELS`, so Notification cards offer it.
5. Check: `make check` — raw: `uv run ruff format --check .`, `uv run ruff check .`, `uv run lint-imports .importlinter`, `uv run ty check`, `uv run pytest --disable-warnings` → all pass; a card with channel `ops` is `SENT`.

## B. A new kind
Example: `discord`.
1. pycraftcore: its connector configuration and a client in `chat` (`DiscordChatClient`) or a module of its own, raising a delivery exception that says whether a failure is permanent. Release it ([[pycraftcore]]).
2. `src/notification_service/domain/model/channel/discord_channel.py`: a `Channel` subclass whose `accepts()` knows the targets Discord can reach.
3. `src/notification_service/adapter/outbound/connector/<kind>/`: a `NotificationConnector` over that client, mapping its errors to `DeliveryFailureException(reason, permanent=…)`. With a `ChatClient`, the existing chat connector already does it.
4. Add the kind to `CHANNEL_KINDS` in `src/bootstrap/di/channel_factory.py`: a builder that reads its connector and returns the channel with its connector.
5. Configure a channel of kind `discord` as in A, and open the pod's egress to it in homelab-infra's `apps/notification-service/values.yaml.gotmpl`.
6. Check: `make check` → all pass; the new kind's tests sit beside `SlackChannel`'s.

## Then
1. Bump the version, release ([[Homelab - Release an app]]), pin it in homelab-infra's `environments/versions.yaml`.
2. `make apply R=notification-service` — raw: `helmfile -l name=notification-service apply`

## Why it works
[[Notification service delivery]] · [[Notification service decisions]]
