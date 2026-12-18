---
type: guide
project: "[[Agent runtime]]"
tags: [guide, agent-runtime]
updated: 2026-12-18
---

# Agent runtime - Run it locally

> Start the agent on your Mac against a model server, a PostgreSQL database and optionally a toolbox, and read its logs.

**Where:** on your Mac, in `agent-runtime` · **All guides:** [[Agent runtime guides]]

## Start it

You need:

- Python 3.14 and [uv](https://docs.astral.sh/uv/)
- an OpenAI-compatible model server
- a PostgreSQL database for conversations and A2A tasks: the agent refuses to start without it
- optionally, an MCP server for tools (the agent starts without one)
- a Keycloak realm to check tokens against, or the homelab's (`OIDC_*`, see [[Agent runtime - Configure it]])

```bash
uv sync --group dev
cp .env.example .env      # fill in the model server, the database and the realm
make migrate              # uv run pycraftcore-migrate migrations
make run                  # uv run granian … --host 127.0.0.1 --port 8001
```

`make migrate` creates the `conversation` schema in the database of `DATABASE_URL`. Every route but the health and version ones needs a Bearer token ([[Access tokens and resource servers]]).

| | Endpoint |
|---|---|
| Chat (SSE) | `POST http://localhost:8001/v1/api2a` |
| Conversations | `GET http://localhost:8001/v1/conversations` |
| Models | `GET http://localhost:8001/v1/models` |
| Health | `GET http://localhost:8001/actuator/health` (also `/health/liveness`, `/health/readiness`) |
| Version | `GET http://localhost:8001/actuator/info` |
| API documentation | `http://localhost:8001/docs` (Swagger UI) and `/docs/openapi.json`, with `WEB_DOCS=true` |

`/health/readiness` answers `503` until the agent has booted, then `200`. The boot log lists the tools found on each MCP server; a server that is down is skipped with a warning.

`make image` builds the image as `agent-runtime:local` (see [[Agent runtime - Release a version]]).

## Read the logs

One format for every line; the third column is the request id (the conversation id on `/v1/api2a`), `-` outside a request:

```text
2026-09-27 10:47:47.785 | INFO     | my-conversation | stream_agent_controller:execute:45 - stream request accepted
2026-09-27 10:47:52.310 | INFO     | my-conversation | handle_message:handle:42 - turn finished: answered, 1/20 steps in 4.5s
```

Every message ends with a `turn finished` line (outcome, steps, duration), or a `turn cancelled after …` warning when the client left first. With `OTEL_EXPORTER_OTLP_ENDPOINT` set, the same lines also go over OTLP to that endpoint (the Alloy receiver in the homelab), with `request_id` as an attribute.

---

## Why it works
- [[Agent runtime layers]] — what boots, and why it starts without a toolbox.
- [[OpenAI-compatible API]] · [[Model Context Protocol]] · [[Database migrations]] · [[Access tokens and resource servers]]
