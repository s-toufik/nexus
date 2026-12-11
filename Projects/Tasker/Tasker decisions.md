---
type: decisions
project: "[[Tasker]]"
tags: [tasker, decisions]
updated: 2026-12-11
---

# Tasker decisions

Why Tasker is built this way, and what was turned down. Newest first.

## 2026-12-11 — Agents are called with the HTTP card
- **Context:** the Agent card ran on the agent's default model, the smallest one, and choosing a model meant a new field, a model list read from every agent's card and a pycraftcore release. An agent's A2A endpoint is a plain JSON-RPC `POST`.
- **Decision:** no Agent card. An HTTP card posts `SendMessage` to `http://agent-<name>:8000/a2a`; the message's metadata carries `autoApprove` and the model, and the answer is read at `body.result.task.artifacts.0.parts.0.text` ([[Tasker - Call an agent from a workflow]]). The HTTP card may wait up to 600 seconds, and fills a JSON body's placeholders escaped.
- **Why:** one card already does it, so Tasker needs no A2A client, agent list or model list of its own; every option the agent accepts is in reach without a Tasker release ([[Agent2Agent protocol]]).
- **Alternatives:** a Model field on the Agent card, filled from each agent's card (more code for one option); a migration turning stored Agent cards into HTTP cards (turned down: only test workflows held them, deleted by hand).
- **Consequences:** tasker-service 2.0.0 (a card kind leaves the API); a stored Agent card no longer loads. A finished agent task still answers `200`: a Condition card on `status.state` tells an answer from a question or a failure.

## 2026-12-11 — One service; runs wait in PostgreSQL, not Kafka
- **Context:** tasker-api and tasker-executor, joined by three topics, were never deployed. The split cost a second service, three topics, sealing, a cancellation broadcast and order expiry, for a homelab that runs a few workflows an hour.
- **Decision:** one tasker-service. A run is a row: `QUEUED`, claimed by a run worker with `FOR UPDATE SKIP LOCKED` and a lease (pycraftcore `work_queue`), walked in the same process, settled once. Cancelling sets `cancel_requested_at`; the worker holding the run sees it within a second. Only notifications leave, through the outbox to Kafka `notifications`.
- **Why:** the database already orders, locks and survives restarts; every replica can serve the API and run workers. Cancel and progress become reads of one row instead of events to fold.
- **Alternatives:** keep the two services (more moving parts than the load needs); a workflow engine such as Temporal (much more to run).
- **Consequences:** [[Tasker run lifecycle]]. A run whose worker dies is failed, never re-run. Runs have no foreign key to workflows, so history outlives deletion. Supersedes the two-services, cancellation and cards entries below.

## 2026-12-11 — Cards: one model, a catalog the UI follows
- **Context:** the UI knew every block kind (forms, ports, defaults) and so did the backend: a new kind touched both repositories.
- **Decision:** `Card` is the base model and each kind a subclass with its own `spec()`, settings, problems and work. `GET /v1/cards` publishes every spec (fields, types, choices, `shown_when`, pairs, ports); homelab-ui draws its palette, inspector and ports from it. Tasks and triggered tasks are gone: a workflow's Trigger card says manual or schedule.
- **Why:** one place describes a kind; adding one is backend-only ([[Tasker - Add a card kind]]).
- **Alternatives:** a JSON schema per kind maintained by hand; keep the kinds in both repositories.
- **Consequences:** migration `014` converts saved blocks to cards; a saved workflow with an unfinished card is kept, with its `problems`, and can't run until fixed.

## 2026-12-11 — Admins stop and remove, never edit or run
- **Context:** an admin needs to stop a runaway schedule or clean up someone's workflows, but a run acts for its owner.
- **Decision:** an admin may see, pause, resume, archive and delete any workflow and cancel any run; revising or running someone else's workflow answers `403`. `AccessPolicy.manages` and `AccessPolicy.ensure_owner` hold the two rules.
- **Why:** stopping is safe whoever does it; acting as someone else is not.
- **Consequences:** the Admin page shows the same workflow table as Workflows without Edit and Run now.

## 2026-12-08 — An admin controls tasks but never runs or edits them
- **Superseded (2026-12-11):** by *Admins stop and remove, never edit or run*.
- **Context:** admins need to stop a runaway schedule or a stuck run, whoever owns it.
- **Decision:** `/v1/admin/*` lists every owner's tasks and runs; an admin may pause, resume, invalidate, delete and cancel, but changing a graph or running it now answers `403`.
- **Why:** a run acts for its owner: its notification cards are sealed with the owner's address. An admin running it would act as someone else.
- **Alternatives:** full admin rights (impersonation by another name); no admin view (a stuck schedule needs `psql`).
- **Consequences:** the UI's admin tables hide Run and Edit; the owner-or-admin rule lives in one class, `AccessPolicy`.

## 2026-12-08 — Cards: the executor publishes what it doesn't run
- **Superseded (2026-12-11):** by *One service; runs wait in PostgreSQL* and *Cards: one model, a catalog*: there is no executor or sealing; a Notification card writes its request to the outbox with the run's owner.
- **Context:** a Notification block must reach notification-service, and the next card kind (a ticket, a chat message) shouldn't need executor code.
- **Decision:** a block whose kind is routed under `cards` in the executor's config is filled (placeholders) and published unchanged to its topic, with an id derived from the task, run and block path. Whatever the consumer needs (the owner's address) is sealed into the card by tasker-api before the run order leaves.
- **Why:** the executor stays generic and user-blind; a new card kind is configuration plus a consumer. The derived id makes a card delivered twice one notification, not two; a new run has a new id, so it notifies again ([[Idempotent consumer]]).
- **Alternatives:** the executor calls notification-service over HTTP (coupling and a user lookup it can't do); notification-service reads `task-runs` and picks out notification blocks (it would have to understand graphs).
- **Consequences:** [[Tasker access and cards]]; adding a card kind is [[Tasker - Add a card kind]].

## 2026-12-08 — Events carry their whole body
- **Context:** the first design sent ids on Kafka and let each consumer call back for the data (reference-based events).
- **Decision:** every event carries everything its reader needs: a run order holds the sealed graph and timeout; a progress event holds the block's output; a card holds the message ([[Event-carried state transfer]]).
- **Why:** no consumer calls another service to understand an event, so one being down doesn't stall the others; fewer calls between services.
- **Alternatives:** reference events plus REST look-ups (rejected: too many calls between services, and the data may have changed by the time it's read).
- **Consequences:** a run uses the graph as it was when requested, even if the task changes later; outputs over 256 KiB travel as a preview.

## 2026-12-08 — Two services: an API that knows users, an executor that doesn't
- **Superseded (2026-12-11):** by *One service; runs wait in PostgreSQL, not Kafka*.
- **Context:** running graphs needs a sandbox, agents and long timeouts; storing them needs users, access rules and schedules.
- **Decision:** tasker-api (users, storage, schedules, access) and tasker-executor (graphs only), joined by Kafka: `tasks` and `task-controls` one way, `task-runs` back.
- **Why:** each scales and fails alone: executors can be added without touching the API, and a stuck run never blocks a page. The executor can't leak what it doesn't know.
- **Alternatives:** one service with a worker pool (simpler, but the HTTP API and long runs share one process and one failure); a workflow engine such as Temporal (much more to run for a homelab).
- **Consequences:** a run is eventually consistent: the page polls `GET /v1/runs/{id}` while progress events arrive.

## 2026-12-08 — Every event leaves through an outbox
- **Context:** "save the run, then publish the order" loses the order if the process dies in between; publishing first announces a run that may never be saved.
- **Decision:** tasker-api writes the row and its event in one PostgreSQL transaction (`tasker.outbox`); pycraftcore's `OutboxRelay` publishes pending rows ([[Transactional outbox]]).
- **Why:** the database and Kafka agree without distributed transactions.
- **Alternatives:** publish after commit and hope; Debezium change-data-capture (another system to run).
- **Consequences:** events can arrive twice: every consumer is idempotent. Published rows are purged after 7 days.

## 2026-12-08 — Cancellation reaches every executor replica
- **Superseded (2026-12-11):** by *One service; runs wait in PostgreSQL, not Kafka*: cancelling is a column the run's worker watches.
- **Context:** a run is executed by whichever replica read its order; tasker-api doesn't know which.
- **Decision:** `task.run.cancelled` goes to `task-controls`, which every replica reads with its own consumer group (named after its host). The replica running it stops at once; an order still waiting is skipped when it arrives. Orders older than `ORDER_EXPIRY_SECONDS` are refused.
- **Why:** no routing table of "who runs what", and a cancel that arrives before its order still wins.
- **Alternatives:** a shared "cancelled" table the executor polls (the executor would need the database); keying cancels to the order's partition (a cancel for a queued order behind a long run would wait).
- **Consequences:** `task-controls` must be kept longer than the order expiry, so a restarted replica remembers.
