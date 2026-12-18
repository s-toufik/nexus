---
type: architecture
project: "[[Notification service]]"
order: 1
tags: [notification-service, architecture, messaging]
updated: 2026-12-18
---

# Notification service delivery

> One door in, one way out per channel. A `notification.requested` event is stored under its id; a delivery worker claims it, asks its channel where it may go, and hands it to that channel's connector, recording every status.

Back: [[Notification service]]

## The path
```text
 tasker-service (Notification card) ─► outbox ─► Kafka "notifications" (key = notification id)
                                                        │
                                                        ▼
            NotificationRequestListener ─► NotificationRequestReader ─► ReceiveNotification
                                                        │   unreadable ─► notifications.dlq
                                                        ▼
                                   INSERT … ON CONFLICT (id) DO NOTHING   ─► PENDING
                                                        │
 DeliveryWorker ─► DeliverNotification ─► PostgresWorkQueue.claim (SKIP LOCKED, lease) ─► SENDING
                                                        │
                    NotificationChannels.route(channel) ─► Channel.target_for(to)
                                                        │   unknown channel, target not allowed ─► FAILED
                                                        ▼
                    connector.deliver ─► Slack chat.postMessage  or  SMTP  ─► SENT (reference)
```
1. **Read.** The listener hands each event to the reader; an event missing what a notification needs goes to `notifications.dlq` at once.
2. **Store once.** The id is the event's `subject`, chosen by the producer: a duplicate event finds the row and changes nothing ([[Idempotent consumer]]).
3. **Claim.** Delivery workers in every replica claim pending rows with `SKIP LOCKED` and a lease, the same pycraftcore `work_queue` Tasker's runs use.
4. **Route.** The channel is looked up by name; `target_for` picks `to` or the channel's default and refuses a target outside its allowed list.
5. **Send.** The connector maps the channel's answer to `SENT` with a reference (a Slack `ts`, an email `Message-ID`), a transient failure (wait 2 s, 4 s … up to `DELIVERY_ATTEMPTS`) or a permanent one.

## Channels
```text
config/<env>/connector/chat.yml   slack:  type chat, engine slack, bot token
config/<env>/connector/mail.yml   smtp:   type mail, engine smtp, account, sender
config/<env>/server/asgi.yml      parameters.channels:
                                    slack: {kind: slack, connector: slack, default_target, allowed_targets}
                                    email: {kind: email, connector: smtp,  default_target, allowed_targets}
```
`Channel` is the base model (name, default target, allowed targets); `SlackChannel` and `EmailChannel` know which targets they can reach (`#channel` or a conversation id; an address, or a whole `@domain` in the allowed list). `ChannelFactory` builds each configured channel with its connector; an empty allowed list lets a channel post anywhere its connector can.

## Statuses
```text
  PENDING ──► SENDING ──► SENT
     ▲           │
     │           ▼
     └─retry── FAILED
```
`Notification` owns the transitions; every update is written only if the row is still in the status the worker read, so a retry, the reaper and a worker never overwrite each other. `ReapInterruptedDeliveries` fails a `SENDING` row whose lease expired: it is never sent twice by itself.

## What counts as permanent
| Channel | Retried | Failed at once |
|---|---|---|
| Slack | network errors, `429`, `5xx`, Slack's own transient errors | other `4xx`, `ok: false` such as `channel_not_found`, `not_in_channel` |
| SMTP | network errors, timeouts, `4xx` replies | `5xx` replies, refused recipients |

## Who sees what
REST checks a Keycloak access token with the role `app:notifications`, as [[Tasker access and cards|tasker-service]] does ([[Access tokens and resource servers]]); each user sees and retries only their own notifications: the `owner` the producer set must equal the token's username. The NetworkPolicy lets only the portal's proxies and the namespaces `apps` and `monitoring` reach the pod.

## Edge cases
- **Slack down for an hour.** Each notification uses its attempts and ends `FAILED`; retry them from Events once it's back.
- **The bot isn't in the channel.** `not_in_channel` is permanent: invite the bot, then retry.
- **Database down.** The consumer retries the event, then dead-letters it; nothing is acknowledged that wasn't stored.

## Check yourself
1. The same `notification.requested` event arrives twice. Why is one message sent?
> [!success]- Answer
> Its id is the event's `subject`. The second insert finds the row already there and does nothing, so only one row is ever queued for delivery.
2. Why is the allowed-target check done by the channel at delivery, not by the producer?
> [!success]- Answer
> The producer doesn't own the rules of each channel, and the configuration may change between request and delivery. Checking at the last moment, in the one service that sends, holds for every producer.
3. A worker dies after Slack accepted the message but before `SENT` was saved. What happens, and why not retry automatically?
> [!success]- Answer
> The lease expires and the reaper marks it `FAILED`. Sending it again could post the message twice; a person sees the failure and decides whether to retry.
