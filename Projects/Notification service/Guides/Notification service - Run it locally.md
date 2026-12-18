---
type: guide
project: "[[Notification service]]"
tags: [guide, notification-service]
updated: 2026-12-18
---

# Notification service - Run it locally

> Get notification-service answering on your Mac and post yourself one Slack message, against a PostgreSQL with the `notification` schema, a Kafka broker and a Slack app.

**Where:** on your Mac, in `notification-service` (and `tasker-service` to ask for one) · **All guides:** [[Notification service guides]]

## 1. Set up
1. Install the toolchain:
   - `make install_dev` — raw: `uv sync --group dev`
2. Fill in the connections:
   - `cp .env.example .env`
   - `DATABASE_*` and `DATABASE_URL` (your PostgreSQL), `KAFKA_SERVERS` (`<host>:<port>`), the realm's `OIDC_*` ([[Access tokens and resource servers]]).
   - Create the schema: `uv run pycraftcore-migrate migrations` (reads `DATABASE_URL`).
   - Slack: `SLACK_BOT_TOKEN` (a Slack app's bot token with `chat:write`), `SLACK_DEFAULT_TARGET` (`#alerts`, a channel the bot was invited to).
   - Email, if you want it: `SMTP_*` (your mail account), `EMAIL_DEFAULT_TARGET` (`you@example.com`), `EMAIL_ALLOWED_TARGETS`.
3. Check: `make check` — raw: `uv run ruff format --check .`, `uv run ruff check .`, `uv run lint-imports .importlinter`, `uv run ty check`, `uv run pytest --disable-warnings` → all pass.

## 2. Run it
1. Start it:
   - `make run` — raw: `uv run granian --interface asgi --factory --host 0.0.0.0 --port 8004 bootstrap.application.notification_application:create_notification_application`
2. Check: `curl http://localhost:8004/actuator/health/readiness` → `200`.

## 3. Post yourself one
`$TOKEN` is an access token of yours with the roles `app:tasker` and `app:notifications`; [[Agent runtime - Call the API#Get a token]] shows how to copy one.

1. Run tasker-service against the same Kafka ([[Tasker - Run it locally]]).
2. Run a draft with a Notification card:
   - `curl -X POST http://localhost:8003/v1/runs -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"name": "hello", "cards": [{"id": "t", "x": 0, "y": 0, "config": {"kind": "trigger", "start": "manual"}}, {"id": "n", "x": 300, "y": 0, "config": {"kind": "notification", "channel": "slack", "subject": "Hello", "body": "*It works*"}}], "connections": [{"id": "t-n", "fromId": "t", "toId": "n", "fromPort": "out"}]}'`
   - → `202`, the run `QUEUED`, then `SUCCEEDED`.
3. Follow it: `curl http://localhost:8004/v1/notifications -H "Authorization: Bearer $TOKEN"` → `SENT` within a few seconds, and the message in the channel.

## If it goes wrong
- **Nothing in the list:** the event didn't arrive: tasker-service's outbox relay or the listener can't reach Kafka; check both logs.
- **`FAILED` with `not_in_channel` or `channel_not_found`:** invite the bot to the channel, or fix the target; then `POST /v1/notifications/<id>/retry`.
- **`FAILED` with `target not allowed`:** the target isn't in `SLACK_ALLOWED_TARGETS` / `EMAIL_ALLOWED_TARGETS`.
- **Email `FAILED`:** `last_error` says what SMTP answered: host, port, `SMTP_SECURITY` or the password.

## Why it works
[[Notification service delivery]]
