---
type: guide
project: "[[Notification service]]"
tags: [guide, notification-service]
updated: 2026-12-08
---

# Notification service - Run it locally

> Get notification-service answering on your Mac and send yourself one email, against a PostgreSQL with the `notification` schema, a Kafka broker and an SMTP account.

**Where:** on your Mac, in `notification-service` · **All guides:** [[Notification service guides]]

## 1. Set up
1. Install the toolchain:
   - `make install_dev` — raw: `uv sync --group dev`
2. Fill in the connections:
   - `cp .env.example .env`
   - `DB_POSTGRES_*` (a database migrated by homelab-infra's `db-migrate`), `KAFKA_SERVERS` (`<host>:<port>`), `SMTP_*` (your mail account), `ALLOWED_RECIPIENTS` (`you@example.com`), `GATEWAY_SECRET` (16 characters or more).
3. Check: `make check` — raw: `uv run ruff format --check .`, `uv run ruff check .`, `uv run ty check`, `uv run pytest --disable-warnings` → all pass.

## 2. Run it
1. Start it:
   - `make run` — raw: `uv run granian --interface asgi --factory --host 0.0.0.0 --port 8004 bootstrap.application.notification_application:create_notification_application`
2. Check: `curl http://localhost:8004/actuator/health/readiness` → `200`.

## 3. Send yourself one
1. Queue it as the gateway would:
   - `curl -X POST http://localhost:8004/v1/notifications -H 'X-Gateway-Secret: <your-secret>' -H 'Remote-User: you' -H 'Remote-Email: you@example.com' -H 'Content-Type: application/json' -d '{"subject": "Hello", "body": "# It works"}'`
   - → `202`, the notification `PENDING`.
2. Follow it: `curl http://localhost:8004/v1/notifications -H 'X-Gateway-Secret: <your-secret>' -H 'Remote-User: you'` → `SENT` within a few seconds, and the email in your inbox.

## If it goes wrong
- **`403` when queuing:** the address isn't in `ALLOWED_RECIPIENTS`.
- **`RETRYING`, then `FAILED`:** `last_error` says what SMTP answered: host, port, `SMTP_SECURITY` or the password.
- **Stays `PENDING`:** the relay or the listener can't reach Kafka; check the log.
