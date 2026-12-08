---
type: architecture
project: "[[Tasker]]"
order: 2
tags: [tasker, architecture, security]
updated: 2026-12-08
---

# Tasker access and cards

> tasker-api is the only Tasker service that knows who you are. It trusts the gateway's identity headers only with the gateway's secret, lets the owner or an admin near a task, and before a run leaves it **seals** the graph's cards with what their consumer needs, so the executor never has to know a user.

Back: [[Tasker]] · Previous: [[Tasker run lifecycle]]

## Who you are
```text
browser ─► Caddy: strip Remote-*, sign-in check, page_access role:admin,role:app:tasker
               │   no_cross_site_writes, /v1/admin → admin_only
               ▼
           + X-Gateway-Secret, Remote-User, Remote-Email, Remote-Groups
               ▼
tasker-api: GatewayIdentityMiddleware (pycraftcore) ─► secret right? user present? else 401
               ▼
           Requester(user, email, groups) ─► AccessPolicy ─► use case
```
1. Caddy removes any `Remote-*` header the browser sent, then sets them from your session ([[Forward authentication]]).
2. The middleware compares `X-Gateway-Secret` in constant time: only Caddy has it (Secret `tasker-gateway`). The pod's NetworkPolicy lets only Caddy in on `:8003` anyway.
3. `Requester` is the domain's view of you; `AccessPolicy` is the one place that decides.

## Who may do what
| | The owner | An admin (`ADMIN_GROUP`, default `role:admin`) | Anyone else |
|---|---|---|---|
| See a task, a scheduled task or a run | yes | yes | `404` |
| Delete, invalidate, pause, resume, cancel | yes | yes | `404` |
| Change a task's graph, run it now | yes | `403` | `404` |
| `/v1/admin/*` | `403` | yes | `403` |

`404` rather than `403` for someone else's task: the answer doesn't tell a stranger the id exists. Admins control, never act: a run is always its owner's ([[Tasker decisions]]).

## Cards: what the executor publishes but doesn't run
A card is a block whose kind the executor routes to a topic instead of running. Today: `notification`.
```text
drawn:   {kind: notification, message: {recipients: [owner], subject, body: "{{ fetch.title }}"}}
            │
            │ tasker-api, when the run is requested: sealed_graph()
            ▼
sealed:  {kind: notification, message: {recipients: [you@example.com], …, owner: you}}
            │
            │ tasker-executor, when the block runs: placeholders filled, id = uuid5(task/run/block path)
            ▼
Kafka "notifications": notification.requested, subject = card id, data = message + correlation
            │
            ▼
notification-service: stores it under that id (insert if absent), sends once
```
1. **Stored as drawn.** The graph you save keeps `owner`: change your address and the next run uses the new one.
2. **Sealed per run.** `owner` in `recipients` becomes your `Remote-Email`; `message.owner` is set to the task's owner whatever the card says, so a card can't claim to be someone else's. Saving refuses (`422`) a card that sends to `owner` when the gateway gave no address.
3. **Filled, not read.** The executor fills `{{ block.path }}` placeholders and publishes; it never looks at recipients.
4. **Idempotent by id.** The id comes from task, run and block path: the same card delivered twice is one notification ([[Idempotent consumer]]); the next run is a new card.

## What the executor can reach
The executor runs your HTTP and code blocks, so its NetworkPolicy is the fence: Kafka, the agents' A2A port, DNS, telemetry, and the internet on ports 80 and 443 (not the home network, the tailnet or the cluster's other pods: an HTTP block can't call the gateway's `/api/…` routes). Code runs in pycraftcore's Python sandbox with a time and memory limit ([[AI agents and sandboxing]]).

## Edge cases
- **No `Remote-Email`** (an account without an address): tasks without `owner` cards still work; one with an `owner` card is refused when saved.
- **An admin cancels your run**: it's `CANCELLED` like any other; Events shows it. There is no record of *who* cancelled yet.
- **Changing a task while it runs**: the running order has its own sealed copy; the change applies from the next run.

## Check yourself
1. Why does tasker-api answer `404`, not `403`, when you open someone else's run?
> [!success]- Answer
> A `403` confirms the id exists and belongs to someone. A `404` gives a stranger nothing; only an admin, who may see it, gets the real answer.
2. A user edits a card's `message.owner` to another account's name. What reaches notification-service?
> [!success]- Answer
> The task's real owner. Sealing overwrites `message.owner` with the owner tasker-api has on the task row, so notifications always land under the account that owns the task.
3. Why does the executor not need to know your address?
> [!success]- Answer
> tasker-api, which knows it from the gateway, writes it into the card before the order is published. The executor only fills placeholders and publishes, so it stays generic and can't leak what it never had.
