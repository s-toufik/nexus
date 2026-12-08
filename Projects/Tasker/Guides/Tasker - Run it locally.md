---
type: guide
project: "[[Tasker]]"
tags: [guide, tasker]
updated: 2026-12-08
---

# Tasker - Run it locally

> Get tasker-api and tasker-executor answering on your Mac, against a PostgreSQL with the `tasker` schema and a Kafka broker.

**Where:** on your Mac, in `tasker-api` and `tasker-executor` · **All guides:** [[Tasker guides]]

## 1. Set up each repository
1. Install the toolchain:
   - `make install_dev` — raw: `uv sync --group dev`
2. Fill in the connections:
   - `cp .env.example .env`
   - tasker-api: `DB_POSTGRES_*` (a database migrated by homelab-infra's `db-migrate`, or the homelab's through a tunnel: [[Homelab - Connect to the databases]]), `KAFKA_SERVERS` (`<host>:<port>`; the homelab's broker from the tailnet is `<HOMELAB_DOMAIN>:9094`), `GATEWAY_SECRET` (16 characters or more, your own).
   - tasker-executor: `KAFKA_SERVERS`, and `AGENTS` / `AGENT_<NAME>_URL` if you want agent blocks.
3. Check: `make check` — raw: `uv run ruff format --check .`, `uv run ruff check .`, `uv run ty check`, `uv run pytest --disable-warnings` → all pass.

## 2. Run both
1. tasker-api: `make run` — raw: `uv run granian --interface asgi --factory --host 0.0.0.0 --port 8003 bootstrap.application.tasker_application:create_tasker_application`
2. tasker-executor: `make run` — raw: `uv run granian --interface asgi --factory --host 0.0.0.0 --port 8005 bootstrap.application.executor_application:create_executor_application`
3. Check: `curl http://localhost:8003/actuator/health` and `curl http://localhost:8005/actuator/health/readiness` → `200`.

## 3. Start a run without the gateway
1. Send what the gateway would:
   - `curl -X POST http://localhost:8003/v1/tasks -H 'X-Gateway-Secret: <your-secret>' -H 'Remote-User: you' -H 'Remote-Email: you@example.com' -H 'Content-Type: application/json' -d '{"name": "hello", "blocks": [{"id": "t", "config": {"kind": "trigger"}}, {"id": "c", "config": {"kind": "code", "script": "result = {\"hello\": \"world\"}"}}], "connections": [{"fromId": "t", "toId": "c"}]}'`
   - → `202` with the task and its `QUEUED` run.
2. Follow it: `curl http://localhost:8003/v1/runs/<run-id> -H 'X-Gateway-Secret: <your-secret>' -H 'Remote-User: you'` → `SUCCEEDED`, with the code block's output.

## If it goes wrong
- **The run stays `QUEUED`:** the executor isn't reading `tasks` (wrong `KAFKA_SERVERS`, or still starting); check its log.
- **`401` on `/v1/*`:** the secret header doesn't match `GATEWAY_SECRET`, or `Remote-User` is missing.
- **`422` when saving:** a notification card sends to `owner` and you sent no `Remote-Email`.
