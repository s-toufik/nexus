---
type: guide
project: "[[Agent runtime]]"
tags: [guide, agent-runtime]
updated: 2026-12-18
---

# Agent runtime - Configure it

> Environment variables, configuration files, the models users can pick, the model each step uses, and more MCP servers.

**Where:** on your Mac (`.env`, `config/`), or the deployment's values · **All guides:** [[Agent runtime guides]]

**Environment variables.** `.env.example` is the reference; the main ones:

| Variable | Default | Meaning |
|---|---|---|
| `AGENT` | `supervisor` | Which agent this process is: the folder `agents/<AGENT>/` ([[Agent runtime agents]]) |
| `AGENTS_DIR` | `./agents` | Where the agent folders are |
| `AGENT_<NAME>_URL` | empty | Where agent `<name>` answers (its root, e.g. `http://agent-observation:8000`), for an agent that calls it; empty: not called |
| `APP_ENV` | `debug` | Which `config/<APP_ENV>/` folder is read |
| `CONFIGURATION_DIR` | `./config` | Where `config/` is |
| `LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING`, `ERROR` or `CRITICAL` |
| `DEPLOYMENT_ENVIRONMENT` | `unknown` | Label shown by `/actuator/info` and on telemetry |
| `MAX_CONCURRENT_STREAMS` | `200` | Open streams accepted at once; above it the API answers `503` |
| `WEB_BASE_PATH` | empty | A prefix for every route, e.g. `/agent-runtime` → `/agent-runtime/v1/api2a`. Starts with `/`, no trailing `/` |
| `APP_ROOT_PATH` | empty | The path the portal serves the agent under, e.g. `/api/agents/supervisor`; set by the `app` chart from the registry, so links and the API documentation carry it |
| `WEB_DOCS` | `false` | `true` serves the API documentation at `<base path>/docs` |
| `AGENT_ANSWER_DELIVERY` | `stream` | `stream`: answers that need no review arrive as `token` events, then `final`. `whole`: only `final` |
| `A2A_URL` | empty | The A2A endpoint the agent card announces, e.g. behind a gateway; empty: the address the card was read from, plus `/a2a` |
| `A2A_TASK_TTL` | `604800` (a week) | How long an A2A task is kept after its last update, in seconds; keep it equal to the conversation's TTL |
| `HOMELAB_LLM_BASE_URL`, `HOMELAB_LLM_API_KEY` | one provider required | The homelab's model server, e.g. `http://<llm-server>:<port>/v1`, and its key (empty for a local server) |
| `NVIDIA_LLM_BASE_URL`, `NVIDIA_LLM_API_KEY` | one provider required | NVIDIA's API, `https://integrate.api.nvidia.com/v1`, and its `nvapi-…` key |
| `TOOLBOX_URL` | required | The toolbox, e.g. `http://<toolbox-host>:<port>/mcp`; the agent adds `/<tool_scope>` |
| `DATABASE_HOST` / `_PORT` / `_NAME` / `_USER` / `_PASSWORD` | `localhost`, `5432`, `agent_runtime` | The agent's PostgreSQL database: conversations and A2A tasks. Unreachable: the agent refuses to start |
| `DATABASE_URL` | required for `make migrate` | The same database as one URL, read by the migrations |
| `CONVERSATION_TTL` | `604800` (a week) | How long a conversation is kept after its last exchange, in seconds |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | empty | Where OTLP goes, e.g. `http://k8s-monitoring-alloy-receiver.telemetry.svc:4317` in the homelab; empty turns telemetry off |
| `OIDC_ISSUER`, `OIDC_JWKS_URL`, `OIDC_AUDIENCE` | required, `homelab-api` | Which access tokens the agent accepts: the realm's public issuer, its in-cluster signing keys, the audience ([[Access tokens and resource servers]]) |
| `APP_REQUIRED_ROLE` | empty | The role a caller needs, `agent:<name>` in the homelab; empty: any valid token |
| `OIDC_TOKEN_URL`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` | required | The agent's own client, used to get a token when it calls a peer |

"Required" variables must exist; an empty value is fine when the feature is unused.

`LOG_LEVEL`, `WEB_BASE_PATH`, `WEB_DOCS`, `MAX_CONCURRENT_STREAMS`, `AGENT_ANSWER_DELIVERY`, `A2A_URL` and `A2A_TASK_TTL` have their defaults in the YAML (`root.yml`, `server/asgi.yml`). In a deployment, never pass one empty (e.g. Compose's `${WEB_DOCS}` with nothing set): an empty variable overrides the YAML default, and the agent refuses to start.

**Configuration files.** `config/root.yml` lists what exists; `config/<APP_ENV>/` defines it:

| File | What you set there |
|---|---|
| `connector/api.yml` | The model server; `timeout` (seconds one model call may wait) and `retry` (retries after a 5xx, a 429 or a connection failure; a silent model is not retried) |
| `connector/mcp.yml` | The MCP servers |
| `connector/database.yml` | How to reach PostgreSQL: host, port, credentials, `timeout`, `pool` |
| `operation/database.yml` | What each use stores where: `conversation_postgresql` (the LangGraph checkpoints and the `conversation` schema, `ttl` from `CONVERSATION_TTL`) and `a2a_tasks_postgresql` (the `tasks_<agent>` table, `ttl` from `A2A_TASK_TTL`). A background job removes what is older than its `ttl` |
| `connector/a2a.yml` and `operation/a2a.yml` | The A2A endpoint the card announces (`A2A_URL`, binding `JSONRPC`), and `agent_peer`, the template of the connector to each peer (`AGENT_<PEER>_URL`) |
| `connector/telemetry.yml` | The OTLP receiver (`OTEL_EXPORTER_OTLP_ENDPOINT`, Alloy in the homelab) |
| `operation/llm.yml` | The models users can pick, and their parameters |
| `operation/agent.yml` | Which model each step uses |
| `server/asgi.yml` | How the API is served: `base_path`, `root_path`, `docs`, `cors_origins`, `resource_server` (which tokens are accepted), `client` (the agent's own credentials) and `parameters` (`max_concurrent_streams`, `answer_delivery`) |

**Models** (`operation/llm.yml`), one entry per model:

| Parameter                | Meaning                                                                                                  | Default            |
|--------------------------|----------------------------------------------------------------------------------------------------------|--------------------|
| `model`                  | The name the model server knows, and the `model_name` requests use                                       | the entry's `name` |
| `temperature`            | Sampling temperature                                                                                     | `0.0`              |
| `max_output_tokens`      | Longest reply                                                                                            | `8000`             |
| `max_context_tokens`     | The model's context window; never more than the server's own (`--ctx-size` for llama.cpp)                | `8000`             |
| `max_iterations`         | Step budget per message                                                                                  | `10`               |
| `max_reflection_retries` | How many times a rejected answer is rewritten                                                            | `2`                |
| `reasoning_effort`       | `null`: no thinking. `low` / `medium` / `high`: think first (slower, needs a larger `max_output_tokens`) | `null`             |

To add a model: add its entry, list it under `operation:` in `config/root.yml`, and restart. An entry's key cannot contain a dot: write `qwen3_5-2b` as the key and `model: qwen3.5-2b` in its parameters.

**Model per step** (`operation/agent.yml`): each step that calls a model has an entry named after its role. Today: `agent_context` (understand), `agent_plan`, `agent_act`, `agent_reflection` (review), `agent_guard` (screen) and `agent_summary`.

- `parameters.model: null`: the step uses the model named in the request.
- `parameters.model: <name>`: the step always uses that model. When `agent_act` is fixed, its entry also sets the step budget (`max_iterations`, `max_reflection_retries`, `max_context_tokens`).

**More MCP servers:** add a connector whose name starts with `external_mcp_` in `connector/mcp.yml`, list it under `mcp:` in `config/root.yml`, and restart. Its tools join the same catalogue:

```yaml
connector:
  external_mcp_analytics:
    name: external_mcp_analytics
    type: mcp
    base_url: https://<analytics-host>/mcp
    timeout: 30
    transport: streamable_http
    auth:
      type: token
      key_name: Authorization
      key_value: ${oc.env:ANALYTICS_MCP_TOKEN,''}
```

## Why it works
- [[pycraftcore configuration]] — connectors, operations, servers, `${oc.env:…}`.
- [[Agent runtime turn]] — the steps a model per step refers to.
