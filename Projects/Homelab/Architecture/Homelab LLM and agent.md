---
type: architecture
project: "[[Homelab]]"
order: 8
tags: [homelab, architecture, ai]
updated: 2026-12-25
---

# Homelab LLM and agent

> An LLM gateway in front of every model, local models served on demand by llama-swap, a team of agents built on one chart, a toolbox they call, and MCP servers that give them read access to Grafana and PostgreSQL. Every call between them carries a Keycloak token with the right role, and every call to the gateway its client's key.

Previous: [[Homelab observability]] · Next: [[Homelab security model]]

**Do it:** [[Homelab - Run the LLM and agent]] · [[Homelab - Add an app]]

## The pieces
```text
 Open WebUI ──► chat-bridge ──► agent-<name> (supervisor or a specialist, your token)
                                     │
                                     ▼
                              agent-supervisor ──► /api/agents/<specialist> ──► agent-<specialist>
                                                 │                                              │
                                                 │ token: role tool:use                         │
                                                 ▼                                              ▼
                                           agent-toolbox ◄──────────────────────────────────────┘
                                                 │
                     ┌───────────────────────────┴──────────────┐
                     ▼                                          ▼
              grafana-mcp (Grafana,                      postgres-mcp (role mcp,
              Viewer token)                              read-only)

 every agent, Open WebUI ── own key ──► agent-llm ──► NVIDIA · Groq · Google · llm (llama-swap, on demand)
```

| Piece | Where | What it is |
|---|---|---|
| `agent-llm` | namespace `apps` | the LLM gateway, [[Agent LLM]]: every model by name, fallbacks, thinking on demand, a key per client; `http://agent-llm.apps.svc/v1`, admin UI at `https://llm-gateway.<tailnet>/ui/` |
| `llm` | namespace `llm` | [[llama-swap]] in front of llama.cpp: one OpenAI-compatible endpoint, `http://llm.llm.svc:8080` ([[OpenAI-compatible API]]), reached through agent-llm as `local/<model>` |
| agents | namespace `apps` | one chart, `agent-runtime`, deployed once per agent with `AGENT=<name>`: a supervisor and specialists such as observation, analysis, coding, security, kitchen and travel |
| `agent-toolbox` | namespace `apps` | the tools the agents call; role `tool:use` |
| `grafana-mcp`, `postgres-mcp` | namespace `llm` | [[Model Context Protocol]] servers: Grafana through a Viewer service account token, PostgreSQL through the read-only role `mcp` in restricted mode |

## Models on demand
llama-swap starts a model's llama.cpp server the first time a request names it, and swaps models in and out inside a memory budget ([[Running LLMs locally]]):

- an **always-on** group keeps one general model loaded, preloaded at start;
- an **on-demand** group loads the others when asked and unloads them when idle;
- models come from Hugging Face as GGUF files and are cached on a 100 GB volume.

The agents and the chat reach these models through agent-llm, next to the hosted ones (NVIDIA, Groq, Google), whose keys are at `llm-gateway`.

## Agents are ordinary apps
Each agent is an entry in the apps registry with `chart: agent-runtime`, its own database, a role and a client:

| Field | Supervisor | A specialist |
|---|---|---|
| `role` | `agent:supervisor` | `agent:<name>` |
| `client.roles` | `tool:use` and every specialist's role | `tool:use` |
| `database` | yes: LangGraph checkpoints, conversation transcripts (`conversation` schema, kept `CONVERSATION_TTL`) and A2A tasks | yes |
| `secrets` | `llm-client`: the agents' key to agent-llm | the same |

So the supervisor may call every specialist, a specialist may call only the toolbox, and users with the right roles may call the supervisor from homelab-ui. Adding an agent is adding an entry ([[Homelab - Add an app]]).

Each agent answers `/v1/conversations` (your own transcripts: list, read, delete) and `/v1/activity` (turns and delegations), which the portal's Agents map polls ([[Agent runtime]]). The agent card and `/actuator` are open; everything else needs a token.

## Edge cases
- **The first call to a model is slow.** Loading takes seconds to minutes. Health checks allow up to an hour.
- **A model's alias must differ from its id.** llama-swap refuses a configuration where an alias repeats the model's own name.
- **The Grafana MCP server waits for a token** you create in Grafana and store at `mcp/grafana`.
- **llama-swap has a UI** at `https://llm.<tailnet>`, behind a Keycloak sign-in for `homelab-admins`: which model is loaded, and its logs ([[Homelab gateway and sign-in#The platform UIs]]).
- **MCP tool parameters are not always Python names.** Grafana's tools have parameters such as `for`, `from` or `filter-query`. pycraftcore 9.1.1 gives each one a safe name (`for_`, `filter_query`) and maps it back on the call; before that, building the tool's signature raised `ValueError` and the toolbox crashed at boot (agent-toolbox 2.0.3, [[2026-12-20 Toolbox crash on Grafana tool parameters]]).
- **The Grafana MCP server checks the Host header.** It accepts only the names in `--allowed-hosts` (by default, loopback ones), so the `mcp` chart lists its Service name, `grafana-mcp.llm.svc:8000`. Without it, every call answers `403 forbidden: host not allowed` and the toolbox shows Grafana `DOWN` ([[2026-12-20 Grafana MCP refuses the toolbox]]).

## Check yourself
1. Why does a specialist agent get only `tool:use` and not the other specialists' roles?
> [!success]- Answer
> Least privilege. A specialist that could call every other agent could be steered, for example by a prompt injection in a tool result, into a chain of calls nobody designed. Only the supervisor orchestrates. Keycloak issues tokens with exactly the client's roles, and each agent checks its own `APP_REQUIRED_ROLE`.
2. Why is `postgres-mcp` read-only and in restricted mode?
> [!success]- Answer
> It runs queries an LLM wrote. Read-only rights (`pg_read_all_data`) mean a bad query can't change data. Restricted mode also refuses statements outside safe reads and limits their cost. An agent can still read a lot, which is why it reaches only the databases the role can connect to.

## Go further
- [llama-swap](https://github.com/mostlygeek/llama-swap)
- [Model Context Protocol](https://modelcontextprotocol.io/)
