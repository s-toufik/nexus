---
type: architecture
project: "[[Tasker]]"
order: 2
tags: [tasker, architecture, security]
updated: 2026-12-18
---

# Tasker access and cards

> tasker-service checks a Keycloak access token on every call, lets the owner or an admin near a workflow, and lets only the owner change or run it. Every card is one model with one subclass per kind; the catalog built from them is all the UI knows about cards.

Back: [[Tasker]] · Previous: [[Tasker run lifecycle]]

## Who you are
```text
browser (homelab-ui) ─► https://homelab.<tailnet>/api/tasker/v1/…   Authorization: Bearer <access token>
               │   the portal Ingress forwards it as it is
               ▼
tasker-service: BearerTokenMiddleware (pycraftcore) ─► signature, issuer, audience homelab-api,
               │                                        role app:tasker? else 401 / 403
               ▼
           Requester(username, groups) ─► WorkflowAccess / AccessPolicy ─► use case
```
1. homelab-ui signs you in with Keycloak and sends your access token with every call ([[Access tokens and resource servers]]).
2. The middleware checks the token against the realm's keys, and that it carries the role `app:tasker`; a missing or expired token is `401`, a missing role `403`.
3. `Requester` is the domain's view of you: the token's username and groups. `AccessPolicy` is the one place that decides.

## Who may do what
| | The owner | An admin (`ADMIN_GROUP`, default `homelab-admins`) | Anyone else |
|---|---|---|---|
| See a workflow or a run | yes | yes | `404` |
| Pause, resume, archive, delete, cancel a run | yes | yes | `404` |
| Revise a workflow, run it now | yes | `403` | `404` |
| `/v1/admin/*` | `403` | yes | `403` |

`404` rather than `403` for someone else's workflow: the answer doesn't tell a stranger the id exists. Admins stop and remove, never act: a run always acts for its owner ([[Tasker decisions]]).

## Cards: one model, a catalog
```text
Card (Base: id, label, x, y; spec(), from_settings(), settings(), problems(), work())
 ├── TriggerCard        manual | schedule (cron, timezone)
 ├── HttpCallCard       ─► HttpRequest        ─► HttpCaller (httpx): APIs, Prometheus, agents (A2A)
 ├── CodeCard           ─► CodeExecution      ─► CodeSandbox (127.0.0.1:8090)
 ├── NotificationCard   ─► NotificationRequest ─► NotificationOutbox ─► Kafka "notifications"
 ├── TransformationCard · ConditionCard (ports true/false) · DelayCard · OutputCard
 └── GroupCard · ForEachCard   containers: their own cards and connections
CardCatalog ─► GET /v1/cards: kind, label, category, ports, fields (type, required, choices, shown_when, pairs)
```
1. **Built from JSON once.** `CardCatalog` turns a saved card's `config` into its subclass; a malformed card is refused (`422`), an unfinished one is kept and listed in `problems`.
2. **Pure until it needs the world.** A card computes its own output, or returns a `work` value (an HTTP call, a code run, a notification, a wait) that `CardActionPerformer` hands to the right outbound port.
3. **Placeholders.** Text fields read `{{ input.path }}` or `{{ <card id>.path }}` from the run so far (pycraftcore `templating`). An HTTP card whose `Content-Type` is `application/json` and whose body is JSON fills the placeholders inside its strings and escapes them, so an answer with quotes or line breaks can't break the request.
4. **The UI follows the catalog.** The palette, the inspector's fields and the canvas's ports all come from `GET /v1/cards`: a new kind needs no UI code ([[Homelab UI Tasker]]).

## A Notification card leaves
```text
NotificationCard.work() ─► NotificationRequest {channel, to, subject, body, format}
     │ id = uuid5(run id / card path)      owner = the run's owner, never the card's
     ▼
tasker.outbox (a row in PostgreSQL)        ─► OutboxRelay ─► Kafka "notifications"
     ▼
notification-service: inserts it if the id is new, delivers it on its channel (Slack, email)
```
The channels a card offers come from `NOTIFICATION_CHANNELS`; notification-service decides where each target may go ([[Notification service delivery]]). The id makes a replayed event one notification, not two ([[Idempotent consumer]]).

## What the service can reach
It runs your HTTP and code cards, so they reach what its pod reaches. An HTTP call to an in-cluster address (a host ending in `.svc` or `.svc.cluster.local`, `SIGNED_CALL_HOSTS`) carries tasker-service's own token, from its client credentials, whose roles are only the agents' (`agent:<name>`): so a card can call an agent, and nothing else in the homelab that checks tokens. Code runs in the sandbox container: no secrets, read-only root, its own memory limit ([[AI agents and sandboxing]]).

## Check yourself
1. Why does tasker-service answer `404`, not `403`, when you open someone else's run?
> [!success]- Answer
> A `403` would confirm the id exists and belongs to someone. `404` gives a stranger nothing; only an admin, who may see it, gets a different answer.

2. An admin may archive your workflow but not run it. Why the difference?
> [!success]- Answer
> Archiving stops something; running acts. A run acts for its owner (its notifications are sent as theirs, its HTTP calls on their behalf), so an admin running it would act as someone else.

3. A Notification card's JSON says `owner: someone-else`. Whose notification is it?
> [!success]- Answer
> The run owner's. The card has no owner field that counts: the request takes `owner` from the run, so a card can't claim to be someone else's.

4. Adding a card kind needs no change in homelab-ui. What makes that work?
> [!success]- Answer
> Every kind's `spec()` lands in `GET /v1/cards`, and the UI draws palette entries, fields and ports from it instead of knowing kinds itself.
