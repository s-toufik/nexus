---
type: project
status: active
started: 2026-09
repos: [agent-toolbox]
tags: [project, agent-toolbox, ai, mcp]
updated: 2026-12-06
---

# Agent toolbox

> An MCP server that gives an agent hands: tools to query data, read and write files, and run Python for analysis in a sandbox where every other tool is callable as a plain function. It also republishes the tools of other MCP servers (Grafana, MongoDB, PostgreSQL) as its own, and serves them by scope: one endpoint per kind of agent, each with its own `python_executor` when the scope lists it.

## In one picture
![[Agent toolbox.canvas]]

## Why it exists
- **Tools are separate from the brain.** [[Agent runtime]] decides; the toolbox acts. Any MCP client can use it, and tools change without touching the agent (it discovers them at start).
- **Code instead of many tool calls.** With `python_executor` and tool access inside the sandbox, the model writes one small program (query, pandas, write a file) instead of ten round trips.
- **Safety in one place.** The sandbox, the working directory, read-only SQL and the homelab's NetworkPolicy fence all live around the toolbox ([[Homelab LLM and agent]]).

## The tools
| Tool | Does |
|---|---|
| `users_tables` | Read-only SQL on the service database; writes and schema changes refused before the database |
| `file_reader`, `file_writer` | Files in the working directory (yml, yaml, json, csv, xlsx, parquet parsed, xls read only; md, txt as text) |
| `python_executor` | Runs Python in a sandbox, for heavy analysis and bulk tool calls; returns `result` and what it printed; on failure, the traceback of its own lines. One per scope that lists it in its `tools`, naming and calling only that scope's tools |
| `grafana_*`, `mongodb_*`, `postgres_*` | Republished from Grafana's, MongoDB's and PostgreSQL's MCP servers |

Endpoints: `/mcp` (every tool, streamable HTTP, a bearer token required), `/mcp/<scope>` (a scope's tools: observation, analysis, coding, security, kitchen, travel), `/actuator/health`, `/health/liveness`, `/health/readiness` (503 until tools are registered), `/actuator/info`, `POST /auth/token` (a token, open like the probes).

## Read it in this order
1. [[Agent toolbox layers]] — one use case, two doors (MCP and the sandbox).
2. [[Agent toolbox sandbox]] — how untrusted Python runs and calls tools back.
3. [[Agent toolbox republished tools]] — other MCP servers' tools, prefixed and allow-listed.

Then [[Agent toolbox decisions]] and [[Agent toolbox guides]].

## Knowledge it uses
[[Model Context Protocol]] · [[AI agents and sandboxing]] · [[Hexagonal architecture]] · [[Dependency injection]] · [[Architecture tests]] · [[Data validation with pydantic and msgspec]] · [[ASGI]] · [[asyncio]] · [[NetworkPolicy]] · [[pycraftcore]]

## Where it stands (2026-12-08)
- **1.4.0, built, not yet released:** notification-service's MCP tools republished as `notification_*` (`status`, `recent`; `send` only when the homelab's `mcp.notification.write` is on), in the observation scope ([[Notification service]]).
- **On `develop` (1.3.4):** telemetry goes to [[Grafana Alloy|Alloy]] (`OTEL_HOST: alloy`, [[2026-12-05 Alloy takes over OTLP and Kafka metrics]]); runs on pycraftcore 7.1.1 and OpenTelemetry 1.46.
- **Up to 1.3.2:** tool scopes, one MCP endpoint each, for the agents of [[Agent runtime agents]], with aliases that fix arguments (`recipes_find` is `mongodb_find` on kitchen's collection). JWT bearer tokens on every MCP endpoint, issued by `POST /auth/token` with a lifetime. MCP through pycraftcore's ports. xlsx, xls and parquet files. `python_executor`'s description is short and the same size for any scope.
- Latest entry: [[2026-12-06 Toolbox and profile catch up]].
- **Released:** v1.1.0 with external MCP tools; the homelab rolls out grafana-mcp, mongodb-mcp, postgres-mcp.
