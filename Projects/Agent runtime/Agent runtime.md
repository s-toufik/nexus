---
type: project
status: active
started: 2026-09
repos: [agent-runtime]
tags: [project, agent-runtime, ai]
updated: 2026-11-25
---

# Agent runtime

> An AI agent served over HTTP. It understands a message, answers straight away when it can, writes a plan when the request needs tools, runs the tools once you approve, reviews its own answer, and streams everything back as server-sent events. One runtime, many agents: a folder `agents/<name>/` makes it the supervisor, observation, analysis, coding, security, kitchen or travel agent, each in its own pod.

## In one picture
![[Agent runtime - Harness.svg]]

The harness around the model, and what it holds: models, memory, protocols. How the parts connect, file by file:

![[Agent runtime.canvas]]

## Why it exists
- **A reliable agent, not a demo.** Explicit routing between steps, plans you approve before anything runs, a self-review, a step budget, resumable plans, a guardrail — the problems real agents face.
- **The brain of the [[Homelab]].** homelab-ui's Agent page and assistant drawer talk to it; its hands are [[Agent toolbox]].
- **A model of clean design.** Hexagonal layers enforced by tests; LangGraph is an adapter, not the architecture.

## What it does
| Endpoint | Gives |
|---|---|
| `POST /v1/api2a` | A conversation turn with this agent, as SSE: `status`, `token`, `final` (with `outcome` and metadata), `error`, `complete` (was `/v1/stream`) |
| `GET /v1/agents` | This agent and the agents it can call |
| `GET /v1/models` | The models a request may name, and the steps pinned to one model |
| `POST /a2a`, `GET /.well-known/agent-card.json` | The same agent for other agents, over [[Agent2Agent protocol\|A2A]] 1.0 (JSON-RPC): each message is a task |
| `/actuator/health`, `/health/liveness`, `/health/readiness`, `/actuator/info` | Health and version |
| `/docs` | Swagger UI, with `WEB_DOCS=true` |

## How it's built
| Part | Technology | Note |
|---|---|---|
| API | FastAPI through `pycraftcore.web_fastapi`, served by Granian; A2A through the official `a2a-sdk` | [[Python web frameworks]], [[ASGI]], [[Agent2Agent protocol]] |
| Agents | `agents/<name>/` read with pycraftcore's `OmegaTreeReader`: identity, tool scope, turn shape, peers, prompts | [[Agent runtime agents]] |
| Steps and routing | Plain Python: `HandleMessage`, step handlers, `TurnPolicy` (the rows an agent's turns allow) | [[Agent runtime turn]] |
| Workflow engine | LangGraph, generated from `TurnPolicy`; a checkpointer stores conversations in MongoDB (SQLite fallback) | [[LangGraph]] |
| Models | LangChain chat models, one adapter per role, any OpenAI-compatible server | [[OpenAI-compatible API]] |
| Tools | MCP through pycraftcore's `McpClient` port, one `SdkMcpClient` per server: the toolbox (the agent's scope, with a bearer token) and any `external_mcp_*` server; other agents through `delegate_tasks` (A2A client), listed in the plan and act prompts | [[Model Context Protocol]], [[Agent2Agent protocol]], [[Tool descriptions]] |
| Foundation | [[pycraftcore]]: configuration, logging, telemetry, web toolkit, MCP ports and their SDK adapter | |
| Evaluation | A separate program testing the running agent, its own project | [[Agent evaluation]] |

## Read it in this order
1. [[Agent runtime layers]] — hexagonal layers, what each holds, how they're wired.
2. [[Agent runtime turn]] — one message through the code, the routing table, LangGraph.
3. [[Agent runtime plans and outcomes]] — what a user sees and why: plans, approval, budgets, outcomes.
4. [[Agent runtime agents]] — one runtime, many agents: folders, prompts, turn shapes, delegation.

Testing a live agent with code checks and a judge model is its own project: [[Agent evaluation]].

Then [[Agent runtime decisions]] and [[Agent runtime guides]].

## Knowledge it uses
[[AI agents and sandboxing]] · [[Agent patterns]] · [[Tool descriptions]] · [[LangGraph]] · [[LLM evaluation]] · [[Guardrails and prompt injection]] · [[Hexagonal architecture]] · [[Dependency injection]] · [[Architecture tests]] · [[Server-sent events]] · [[ASGI]] · [[Python web frameworks]] · [[Data validation with pydantic and msgspec]] · [[asyncio]] · [[Retry and backoff]] · [[OpenTelemetry]] · [[MongoDB]] · [[Git flow]]

## Where it stands (2026-12-08)
- **2.4.7, built, not yet released:** the supervisor asks its peers through pycraftcore 7.2's `a2a` module (`SdkA2aClient`), which streams the peer's task and cancels it on the peer when the asker stops following; the hand-written `PeerTask` is gone. tasker-executor's Agent block uses the same client.
- **On `develop` (2.4.6):** seven agents from `agents/`, one pod each. The supervisor answers what needs no data and delegates the rest over A2A with `delegate_tasks`; its plan and act prompts list the agents it found, with their skills. A delegated task is released with `CancelTask` once it stops being followed, not only on a clean finish.
- **Telemetry goes to [[Grafana Alloy|Alloy]]** (`OTEL_HOST: alloy`), on pycraftcore 7.1.1 and OpenTelemetry 1.46 since 2.4.5/2.4.6.
- **`STORAGE_FALLBACK`** (2.4.3) lets several replicas share MongoDB/PostgreSQL safely instead of each falling back to its own SQLite file — see [[Agent runtime decisions]] and [[Agent runtime turn]].
- MCP goes through pycraftcore's ports, and the toolbox is called with a bearer token (`TOOLBOX_TOKEN`). Needs pycraftcore 7.1.1 and an agent-toolbox 1.3 with scopes and tokens.
- Latest entry: see the [[Log]].
- **Released:** v1.0.0 on the homelab.
- **Repository:** [[agent-runtime]]. Evaluating it from outside is its own project, [[Agent evaluation]] (out of the runtime since 2026-11-15).
