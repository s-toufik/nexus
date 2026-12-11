---
type: guide
project: "[[Tasker]]"
tags: [guide, tasker]
updated: 2026-12-11
---

# Tasker - Run it locally

> Get tasker-service and its code sandbox answering on your Mac, against a PostgreSQL with the `tasker` schema and a Kafka broker, and run a draft workflow.

**Where:** on your Mac, in `tasker-service` · **All guides:** [[Tasker guides]]

## 1. Set up
1. Install the toolchain:
   - `make install_dev` — raw: `uv sync --group dev`
2. Fill in the connections:
   - `cp .env.example .env`
   - `DB_POSTGRES_*` (a database migrated by homelab-infra's `db-migrate`, or the homelab's through a tunnel: [[Homelab - Connect to the databases]]), `KAFKA_SERVERS` (`<host>:<port>`), `GATEWAY_SECRET` (16 characters or more), and `AGENTS` / `AGENT_<NAME>_URL` if you want Agent cards.
3. Check: `make check` — raw: `uv run ruff format --check .`, `uv run ruff check .`, `uv run lint-imports .importlinter`, `uv run ty check`, `uv run pytest --disable-warnings` → all pass.

## 2. Run it
1. The sandbox, in its own terminal:
   - `make sandbox` — raw: `uv run granian --interface asgi --factory --host 127.0.0.1 --port 8090 bootstrap.application.sandbox_application:create_sandbox_application`
2. The service:
   - `make run` — raw: `uv run granian --interface asgi --factory --host 0.0.0.0 --port 8003 bootstrap.application.tasker_application:create_tasker_application`
3. Check: `curl http://localhost:8003/actuator/health/readiness` → `200`.

## 3. Run a draft without the gateway
1. Send what the gateway would:
   - `curl -X POST http://localhost:8003/v1/runs -H 'X-Gateway-Secret: <your-secret>' -H 'Remote-User: you' -H 'Content-Type: application/json' -d '{"name": "hello", "cards": [{"id": "t", "x": 0, "y": 0, "config": {"kind": "trigger", "start": "manual"}}, {"id": "c", "x": 300, "y": 0, "config": {"kind": "code", "script": "result = {\"hello\": \"world\"}"}}], "connections": [{"id": "t-c", "fromId": "t", "toId": "c", "fromPort": "out"}]}'`
   - → `202` with the run `QUEUED`.
2. Follow it: `curl http://localhost:8003/v1/runs/<run-id> -H 'X-Gateway-Secret: <your-secret>' -H 'Remote-User: you'` → `SUCCEEDED`, with a step per card and the code card's output.

## If it goes wrong
- **The run stays `QUEUED`:** no run worker is claiming (the service is still starting, or `RUN_WORKERS` is 0); check the log.
- **The code card fails with a connection error:** the sandbox isn't running on `SANDBOX_URL`.
- **`401` on `/v1/*`:** the secret header doesn't match `GATEWAY_SECRET`, or `Remote-User` is missing.
- **`422`:** a card or connection is malformed; the answer says which.

## Why it works
[[Tasker run lifecycle]] · [[Tasker access and cards]]
