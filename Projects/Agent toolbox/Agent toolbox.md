---
type: project
status: active
started: 2026-09
repos: [agent-toolbox]
tags: [project, agent-toolbox, ai, mcp]
updated: 2026-12-20
---

# Agent toolbox

> An MCP server that gives an agent hands: tools to query data, read and write files, and run Python for analysis in a sandbox where every other tool is callable as a plain function. It also republishes the tools of other MCP servers (Grafana, PostgreSQL) as its own, and serves them by scope: one endpoint per kind of agent, each with its own `python_executor` when the scope lists it.

## In one picture
![[Agent toolbox.canvas]]

## Why it exists
- **Tools are separate from the brain.** [[Agent runtime]] decides; the toolbox acts. Any MCP client can use it, and tools change without touching the agent (it discovers them at start).
- **Code instead of many tool calls.** With `python_executor` and tool access inside the sandbox, the model writes one small program (query, pandas, write a file) instead of ten round trips.
- **Safety in one place.** The sandbox, the working directory, read-only SQL and the homelab's NetworkPolicy fence all live around the toolbox ([[Homelab LLM and agent]]).

## The tools
| Tool | Does |
|---|---|
| `file_reader`, `file_writer` | Files in the working directory (yml, yaml, json, csv, xlsx, parquet parsed, xls read only; md, txt as text) |
| `python_executor` | Runs Python in a sandbox, for heavy analysis and bulk tool calls; returns `result` and what it printed; on failure, the traceback of its own lines. One per scope that lists it in its `tools`, naming and calling only that scope's tools |
| `grafana_*`, `postgres_*` | Republished from Grafana's and PostgreSQL's MCP servers |
| `kitchen_query`, `recipes_table`, … | Aliases of the kitchen scope: a `postgres_*` tool with its own name, description and fixed arguments, on the kitchen database |

Endpoints: `/mcp` (every tool, streamable HTTP), `/mcp/<scope>` (a scope's tools: observation, analysis, coding, security, kitchen, travel), both behind a Keycloak access token with the role `tool:use` ([[Access tokens and resource servers]]); `/actuator/health`, `/health/liveness`, `/health/readiness` (503 until tools are registered), `/actuator/info`, open for the probes. In the homelab the agents call `http://agent-toolbox.apps.svc/mcp/<scope>`; through the portal it is `https://homelab.<tailnet>/api/toolbox/mcp`.

## Read it in this order
1. [[Agent toolbox layers]] — one use case, two doors (MCP and the sandbox).
2. [[Agent toolbox sandbox]] — how untrusted Python runs and calls tools back.
3. [[Agent toolbox republished tools]] — other MCP servers' tools, prefixed and allow-listed.

Then [[Agent toolbox decisions]] and [[Agent toolbox guides]].

## Knowledge it uses
[[Model Context Protocol]] · [[AI agents and sandboxing]] · [[Hexagonal architecture]] · [[Dependency injection]] · [[Architecture tests]] · [[Data validation with pydantic and msgspec]] · [[ASGI]] · [[asyncio]] · [[NetworkPolicy]] · [[Access tokens and resource servers]] · [[pycraftcore]]

## Where it stands (2026-12-20)
- **Deployed:** 2.0.3, the version in homelab-infra's `gitops/releases/agent-toolbox.yaml`: on pycraftcore 9.1.1, it serves Grafana's tools whose parameters aren't Python names (`for` → `for_`), and a failed publish no longer ends its reconcile loop ([[2026-12-20 Toolbox crash on Grafana tool parameters]]). 84 MCP tools reach the agents.
- **2.0.0** runs behind the homelab's portal at `/api/toolbox`: every MCP endpoint checks a Keycloak access token with the role `tool:use`, which each agent gets with its own client credentials. The toolbox's own token endpoint and `users_tables` are gone.
- Republished tools come from Grafana's and PostgreSQL's MCP servers; the kitchen scope's aliases read the kitchen database through `postgres_*`.
- Tool scopes, one MCP endpoint each, for the agents of [[Agent runtime agents]]; xlsx, xls and parquet files; `python_executor`'s description is short and the same size for any scope.
- Telemetry goes over OTLP to the [[Grafana Alloy|Alloy]] receiver named by `OTEL_EXPORTER_OTLP_ENDPOINT`.
- **README** rewritten (2026-12-20): Keycloak tokens with `tool:use`, the scopes, the kitchen tools, configuration, and how to list each scope's tools.
- Latest entry: [[2026-12-20 Toolbox crash on Grafana tool parameters]].
