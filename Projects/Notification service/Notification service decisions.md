---
type: decisions
project: "[[Notification service]]"
tags: [notification-service, decisions]
updated: 2026-12-08
---

# Notification service decisions

Why the notification service is built this way, and what was turned down. Newest first.

## 2026-12-08 — The producer chooses the id; the consumer inserts if absent
- **Context:** Kafka delivers at least once, and a producer may send the same request again after a timeout.
- **Decision:** the event's `subject` is the notification id. `DispatchNotification` registers it with `INSERT … ON CONFLICT (id) DO NOTHING`, skips one already settled, and sends.
- **Why:** a duplicate costs one cheap insert, never a second email ([[Idempotent consumer]]). The REST API's own row and its outbox event meet on the same id.
- **Alternatives:** a separate "processed events" table (a second write for the same fact); exactly-once Kafka transactions (they don't cover the SMTP call anyway).
- **Consequences:** producers must use stable ids: Tasker derives them from task, run and block.

## 2026-12-08 — A recipient allowlist, empty by default
- **Context:** an agent with `send`, or a mistyped card, could mail anyone from the homelab's account.
- **Decision:** `ALLOWED_RECIPIENTS` lists addresses or `@domains` mail may go to; empty means nobody. Checked when a notification is requested and again before sending.
- **Why:** a misused sender is a spam and reputation problem that's hard to undo; the allowlist makes the safe state the default.
- **Alternatives:** trust the callers (every caller becomes a way to mail the world).
- **Consequences:** a new recipient is a Secret change (`notification-smtp/allowed-recipients`) and a restart.

## 2026-12-08 — Agents read freely, send only when switched on
- **Context:** the observation agent should be able to tell you whether a notification went out; sending is an action with consequences.
- **Decision:** the MCP server always offers `status` and `recent`; `send` exists only with `MCP_SEND_ENABLED` (`mcp.notification.write` in homelab-infra), and what it sends is owned by `MCP_OWNER`.
- **Why:** the same read/write switch as the PostgreSQL and MongoDB MCP servers: reading is safe, writing is a decision.
- **Consequences:** agent-toolbox republishes the tools as `notification_*`; the observation scope gets them.

## 2026-12-08 — Permanent and temporary failures are told apart
- **Context:** an SMTP `4xx` may pass in a minute; a `5xx` or a refused recipient won't.
- **Decision:** a channel raises `DeliveryFailureException(reason, permanent=…)`. Temporary: `RETRYING`, back-off doubling from `DELIVERY_RETRY_DELAY`, up to `DELIVERY_ATTEMPTS`. Permanent: `FAILED` at once.
- **Why:** retrying what can't succeed wastes attempts and delays the honest answer ([[Retry and backoff]]).
- **Consequences:** a `FAILED` notification can be retried by hand (`POST /v1/notifications/{id}/retry`, the Events page).
