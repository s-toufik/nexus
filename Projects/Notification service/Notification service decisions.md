---
type: decisions
project: "[[Notification service]]"
tags: [notification-service, decisions]
updated: 2026-12-11
---

# Notification service decisions

Why the notification service is built this way, and what was turned down. Newest first.

## 2026-12-11 — Channels are configuration: a kind, a connector, allowed targets
- **Context:** email was the only channel, wired in code; Slack is the channel wanted first, and more will follow.
- **Decision:** `parameters.channels` names each channel with its `kind` (`slack`, `email`), the pycraftcore connector it uses (`chat` or `mail`), a default target and the targets it may post to. `Channel` is the base model; `SlackChannel` and `EmailChannel` check their targets; `ChannelFactory` maps a kind to its builder.
- **Why:** another workspace, mail server or audience is YAML; another kind is one model, one connector and one line in `CHANNEL_KINDS`. Slack and SMTP clients live in pycraftcore, usable by any service.
- **Alternatives:** one hard-coded class per channel (every change is a release); a generic webhook channel only (loses Slack's and SMTP's own error rules).
- **Consequences:** the allowed list moved from `ALLOWED_RECIPIENTS` to each channel (`SLACK_ALLOWED_TARGETS`, `EMAIL_ALLOWED_TARGETS`); Secret `notification-slack` holds the bot token.

## 2026-12-11 — Kafka is the only door in; deliveries wait in PostgreSQL
- **Context:** 0.1.0 had three doors (Kafka, REST send, MCP send), an outbox of its own and delivery inside the consumer, so a slow SMTP server held up the topic.
- **Decision:** notifications arrive on `notifications` only. The consumer just stores them `PENDING`; delivery workers claim them from the same table with pycraftcore's `work_queue` (`SKIP LOCKED`, lease). REST lists and retries. The MCP server is removed; an agent-facing way to notify will be designed later.
- **Why:** one path to test and secure; the topic is drained at insert speed whatever the channels do; retries and lost workers are handled by the queue, as in Tasker.
- **Alternatives:** keep delivering inside the consumer (back-pressure on Kafka); keep REST send for the UI (no page needs it).
- **Consequences:** no `RETRYING` status: a row stays `SENDING` between attempts, with `last_error`. A delivery whose worker dies is `FAILED`, never sent twice by itself.

## 2026-12-08 — The producer chooses the id; the consumer inserts if absent
- **Context:** Kafka delivers at least once, and a producer may send the same request again after a timeout.
- **Decision:** the event's `subject` is the notification id. `ReceiveNotification` stores it with `INSERT … ON CONFLICT (id) DO NOTHING`; only a stored row is ever delivered.
- **Why:** a duplicate costs one cheap insert, never a second email ([[Idempotent consumer]]).
- **Alternatives:** a separate "processed events" table (a second write for the same fact); exactly-once Kafka transactions (they don't cover the SMTP call anyway).
- **Consequences:** producers must use stable ids: Tasker derives them from the run and the card path.

## 2026-12-08 — A recipient allowlist, empty by default
- **Superseded (2026-12-11):** by *Channels are configuration*: each channel has its own allowed targets; empty means anywhere its connector can reach.
- **Context:** an agent with `send`, or a mistyped card, could mail anyone from the homelab's account.
- **Decision:** `ALLOWED_RECIPIENTS` lists addresses or `@domains` mail may go to; empty means nobody. Checked when a notification is requested and again before sending.
- **Why:** a misused sender is a spam and reputation problem that's hard to undo; the allowlist makes the safe state the default.
- **Alternatives:** trust the callers (every caller becomes a way to mail the world).
- **Consequences:** a new recipient is a Secret change (`notification-smtp/allowed-recipients`) and a restart.

## 2026-12-08 — Agents read freely, send only when switched on
- **Superseded (2026-12-11):** by *Kafka is the only door in*: the MCP server is removed for now.
- **Context:** the observation agent should be able to tell you whether a notification went out; sending is an action with consequences.
- **Decision:** the MCP server always offers `status` and `recent`; `send` exists only with `MCP_SEND_ENABLED` (`mcp.notification.write` in homelab-infra), and what it sends is owned by `MCP_OWNER`.
- **Why:** the same read/write switch as the PostgreSQL and MongoDB MCP servers: reading is safe, writing is a decision.
- **Consequences:** agent-toolbox republishes the tools as `notification_*`; the observation scope gets them.

## 2026-12-08 — Permanent and temporary failures are told apart
- **Context:** an SMTP `4xx` may pass in a minute; a `5xx` or a refused recipient won't.
- **Decision:** a channel raises `DeliveryFailureException(reason, permanent=…)`. Temporary: another attempt, back-off doubling from `DELIVERY_RETRY_DELAY`, up to `DELIVERY_ATTEMPTS`. Permanent: `FAILED` at once.
- **Why:** retrying what can't succeed wastes attempts and delays the honest answer ([[Retry and backoff]]).
- **Consequences:** a `FAILED` notification can be retried by hand (`POST /v1/notifications/{id}/retry`, the Events page).
