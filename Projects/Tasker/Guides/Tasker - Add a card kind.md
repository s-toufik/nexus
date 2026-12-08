---
type: guide
project: "[[Tasker]]"
tags: [guide, tasker]
updated: 2026-12-08
---

# Tasker - Add a card kind

> Add a block the executor publishes to a topic for another service to handle, like `notification`. The executor needs no code: a route in its config is enough.

**Where:** on your Mac, in `tasker-executor`, `tasker-api`, `homelab-ui` and the consuming service · **All guides:** [[Tasker guides]]

Example: a `ticket` card that a hypothetical `tickets-service` turns into an issue.

## 1. Route it in the executor
1. In `config/<APP_ENV>/server/asgi.yml`, under `cards`:
   - `ticket: {topic: ${oc.env:TICKETS_TOPIC,tickets}, type: ticket.requested}`
2. Add `TICKETS_TOPIC` to `.env.example` and to `devops/helm/values.yml`.
3. Check: `make check` → pass; a run with a `ticket` block reports `{"card_id": …, "topic": "tickets"}` as the block's output.

## 2. Accept it in tasker-api
1. Add `ticket` to `BLOCK_KINDS` in `src/tasker_api/domain/workflow/workflow_graph.py`.
2. If the consumer needs something only tasker-api knows (the owner, their address), seal it in `src/tasker_api/domain/card/` the way `NotificationCard` is, and call it from `sealed_graph`.
3. Check: `make check` → pass; saving a graph with a `ticket` block answers `200`, not `422`.

## 3. Draw it in homelab-ui
1. Add the kind to `BLOCK_KINDS` in `src/app/features/tasker/domain/block-kind.ts` (label, colour, icon).
2. Add its config type and `defaultConfig` case in `domain/workflow.ts`, and its form in `components/block-inspector/`.
3. Check: `make check` → pass; the palette shows the block and the inspector edits its `message`.

## 4. Consume it
1. In the consuming service, read `ticket.requested` from `tickets`; use the event's `subject` (the card id) as the key you store under, insert-if-absent ([[Idempotent consumer]]).
2. Check: a run sends one event per ticket block; running the same order twice stores one ticket.

## 5. Ship it
1. Bump each repository's version, release them ([[Homelab - Release an app]]), pin them in homelab-infra's `environments/versions.yaml`.
2. Topics are created on first use (`KAFKA_AUTO_CREATE_TOPICS_ENABLE`); if the consumer reads before anything is published, create the topic first in Kafka UI.
3. `make apply G=apps` — raw: `helmfile -l group=apps apply`
