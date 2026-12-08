---
type: architecture
project: "[[Notification service]]"
order: 1
tags: [notification-service, architecture, messaging]
updated: 2026-12-08
---

# Notification service delivery

> Three doors in, one way out. Whatever asks — a Kafka event, a REST call, an agent — becomes a `notification.requested` event; the consumer stores it under its id, sends it, and records every attempt.

Back: [[Notification service]]

## The path
```text
 REST POST /v1/notifications ─┐
 MCP send ────────────────────┴─► RequestNotification ─► notifications row (PENDING) + outbox row
                                                                     │ one transaction
                                                         OutboxRelay ◄┘
                                                              │
 tasker-executor (Notification card) ───────────────► Kafka "notifications" (key = notification id)
                                                              │
                                                              ▼
                       NotificationRequestListener ─► NotificationRequestReader ─► DispatchNotification
                                                                                       │
                         register (insert if absent) ─► settled? skip ─► policy ─► SMTP, saving each status
```
1. **Ask.** REST and MCP go through `RequestNotification`: recipients checked against the allowlist, row and event written together ([[Transactional outbox]]). Tasker publishes straight to the topic.
2. **Read.** The listener hands each event to the reader; an event missing what a notification needs goes to `notifications.dlq` at once.
3. **Register.** `INSERT … ON CONFLICT (id) DO NOTHING`: the REST row and its event meet; a duplicate event finds the row ([[Idempotent consumer]]).
4. **Skip what's done.** A notification already `SENT` or `FAILED` is not sent again.
5. **Send.** The policy is checked again (the allowlist may have changed), then the channel tries up to `DELIVERY_ATTEMPTS` times.

## Statuses
```text
  PENDING ──► SENDING ──► SENT
                 │  ▲
                 ▼  │
              RETRYING ──► FAILED ──► (retry) ──► PENDING
```
`Notification` owns the transitions; `attempts` and `last_error` are saved at each one. `SENT` means the SMTP server accepted it: recipients it refused are listed in `last_error`.

## The email
`format: markdown` renders HTML beside the plain text (a `multipart/alternative` message); `text` sends the plain text alone. HTML in the body is escaped, so a message can show markup but never run it.

## Who sees what
- REST: `X-Gateway-Secret` + `Remote-User`, as for [[Tasker access and cards|tasker-api]]; each user sees only their own notifications. Caddy lets in admins and people given Tasker.
- MCP: only agent-toolbox may reach `:8004` (NetworkPolicy), and the MCP endpoint accepts only its own host name; `status` and `recent` show every owner's notifications, for the agent that watches the homelab.

## Edge cases
- **SMTP down for an hour.** Each notification uses its attempts and ends `FAILED`; retry them from Events once it's back.
- **Database down.** The consumer retries the event, then dead-letters it; nothing is acknowledged that wasn't stored.
- **A recipient outside the allowlist.** REST answers `403`; an event is stored `FAILED` with the reason, so you can see it was asked for.

## Check yourself
1. The same `notification.requested` event arrives twice. Why is one email sent?
> [!success]- Answer
> Its id is the event's `subject`. The second arrival's insert finds the row already there, and the notification is `SENT`, so dispatch skips it.
2. Why does `DispatchNotification` check the allowlist again when the request already passed it?
> [!success]- Answer
> Events from Kafka never went through `RequestNotification`, and the allowlist may have changed between request and delivery. Checking at the last moment is the only check that holds for every door in.
3. Why is a `5xx` from SMTP not retried?
> [!success]- Answer
> It's permanent: the server refused the message or the recipient for good. Retrying only delays the `FAILED` status and burns attempts; a person must fix the cause and retry by hand.
