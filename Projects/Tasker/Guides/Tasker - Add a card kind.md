---
type: guide
project: "[[Tasker]]"
tags: [guide, tasker]
updated: 2026-12-18
---

# Tasker - Add a card kind

> Add a kind of card to tasker-service. The UI needs no change: it draws every kind from the catalog.

**Where:** on your Mac, in `tasker-service` (and the consuming service, if the card sends something out) · **All guides:** [[Tasker guides]]

Example: a `ticket` card that asks a hypothetical `tickets-service` for an issue, through Kafka like the Notification card.

## 1. The model
1. Add `TICKET = "ticket"` to `CardKind` (`src/tasker_service/domain/model/card/card_kind.py`).
2. Write `src/tasker_service/domain/model/card/ticket_card.py`: `TicketCard(Card)` with `spec()` (label, category, ports, fields `title` and `body`), `from_settings()`, `settings()`, `problems()` and `work()`.
3. `work()` returns a new `TicketRequest(Work)` in `card_work.py`, with an id from `uuid5(<namespace>, f"{run id}/{card path}")` so a replay is one ticket.
4. Check: `make test` — raw: `uv run pytest --disable-warnings` → pass.

## 2. The way out
1. Add the outbound port `src/tasker_service/application/port/outbound/ticket_outbox.py`.
2. In `CardActionPerformer.perform`, add `case TicketRequest():` that calls it.
3. Write the adapter `src/tasker_service/adapter/outbound/ticket/outbox_ticket_outbox.py` over pycraftcore's outbox, topic from `TICKETS_TOPIC`.
4. Add `TICKETS_TOPIC` to `.env.example`, `config/<APP_ENV>/server/asgi.yml` and `devops/helm/values.yml`.

## 3. Register it
1. Add `TicketCard` to `CARD_KINDS` in `src/bootstrap/di/tasker_di.py`, and wire the adapter in the DI.
2. Add it to `KINDS` in `tests/cards.py`, and write its tests beside the other cards'.
3. Check: `make check` — raw: `uv run ruff format --check .`, `uv run ruff check .`, `uv run lint-imports .importlinter`, `uv run ty check`, `uv run pytest --disable-warnings` → all pass.
4. Check: `make run` — raw: `uv run granian --interface asgi --factory --host 0.0.0.0 --port 8003 bootstrap.application.tasker_application:create_tasker_application`; `GET /v1/cards` lists `ticket` with its fields; the Tasker palette in homelab-ui shows it.

## 4. Consume it
1. In the consuming service, read `ticket.requested` from `tickets`; store under the event's `subject` (the ticket id), insert-if-absent ([[Idempotent consumer]]).
2. Check: a run with one Ticket card sends one event; replaying it stores one ticket.

## 5. Ship it
1. Declare the topic in homelab-infra (`gitops/local/kafka`), and give each app its access in the apps registry: `kafka.write` for tasker-service, `kafka.read` and a group for the consumer ([[Homelab - Use Kafka]]).
2. Bump the versions and release both apps: each tag's promote pull request deploys it ([[Homelab - Release an app]]).

## Why it works
[[Tasker access and cards]] · [[Transactional outbox]] · [[Idempotent consumer]]
