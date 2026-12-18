---
type: guide
project: "[[Agent toolbox]]"
tags: [guide, agent-toolbox]
updated: 2026-12-18
---

# Agent toolbox - Run it locally

> Start the MCP server on your Mac, see its tools, read its logs.

**Where:** on your Mac, in `agent-toolbox` · **All guides:** [[Agent toolbox guides]]

## Start it

Requirements: Python 3.14, [uv](https://docs.astral.sh/uv/), and a Keycloak realm to check tokens against, or the homelab's (`OIDC_*`, see [[Agent toolbox - Configure it]]).

```bash
uv sync --group dev
cp .env.example .env      # fill in the paths, the URL clients will use and the realm
make run                  # uv run granian … --host 0.0.0.0 --port 8001
```

| | Endpoint |
|---|---|
| MCP (streamable HTTP) | `http://localhost:8001/mcp`, and `/mcp/<scope>`; a Bearer token with the role `tool:use` |
| Health | `GET http://localhost:8001/actuator/health` (also `/health/liveness`, `/health/readiness`) |
| Version | `GET http://localhost:8001/actuator/info` |

`/health/readiness` answers `503` until the server has tools registered.

With Docker: `make docker_build` builds the image.

## Read the logs

One format for every line the service writes; the third column is the request id sent by the client in `X-Request-ID`. Tool calls made from sandboxed code keep the id of the request that started them.

```text
2026-09-27 10:47:47.785 | INFO     | my-conversation | invoke_tool_usecase:invoke:23 - tool 'file_reader' invoked
```

With `OTEL_EXPORTER_OTLP_ENDPOINT` set, the same lines also go over OTLP to that endpoint (the Alloy receiver in the homelab). Granian's own start and stop lines (`[INFO] Starting granian…`) keep Granian's format; access-log lines carry no request id.

---

## Why it works
- [[Agent toolbox layers]] · [[Model Context Protocol]]
