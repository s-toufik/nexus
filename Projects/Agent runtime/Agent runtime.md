---
type: project
status: active
started: 2026-09
repos: [agent-runtime]
tags: [project, agent-runtime, ai]
updated: 2026-12-26
---

# Agent runtime

> An AI agent served over HTTP. It understands a message, answers straight away when it can, writes a plan when the request needs tools, runs the tools once you approve, reviews its own answer, and streams everything back as server-sent events. One runtime, many agents: a folder `agents/<name>/` makes it the supervisor, observation, analysis, coding, security, kitchen or travel agent, each in its own pod.

## In one picture
![[Agent runtime - Harness.svg]]

The harness around the model, and what it holds: models, memory, protocols. How the parts connect, file by file:

![[Agent runtime.canvas]]

## Why it exists
- **A reliable agent, not a demo.** Explicit routing between steps, plans you approve before anything runs, a self-review, a step budget, resumable plans, a guardrail — the problems real agents face.
- **The brain of the [[Homelab]].** The chat (Open WebUI, through [[chat-bridge]]) talks to it with each person's own token; its hands are [[Agent toolbox]].
- **A model of clean design.** Hexagonal layers enforced by tests; LangGraph is an adapter, not the architecture.

## What it does
| Endpoint | Gives |
|---|---|
| `POST /v1/api2a` | A conversation turn with this agent, as SSE: `status`, `token`, `final` (with `outcome` and metadata), `error`, `complete` (was `/v1/stream`) |
| `GET /v1/agents` | This agent and the agents it can call |
| `POST /a2a`, `GET /.well-known/agent-card.json` | The same agent for other agents, over [[Agent2Agent protocol\|A2A]] 1.0 (JSON-RPC): each message is a task |
| `/actuator/health`, `/health/liveness`, `/health/readiness`, `/actuator/info` | Health and version |
| `/docs` | Swagger UI, with `WEB_DOCS=true` |

## How it's built
| Part | Technology | Note |
|---|---|---|
| API | FastAPI through `pycraftcore.web_fastapi`, served by Granian; A2A through the official `a2a-sdk` | [[Python web frameworks]], [[ASGI]], [[Agent2Agent protocol]] |
| Agents | `agents/<name>/` read with pycraftcore's `OmegaTreeReader`: identity, tool scope, turn shape, peers, prompts | [[Agent runtime agents]] |
| Steps and routing | Plain Python: `HandleMessage`, step handlers, `TurnPolicy` (the rows an agent's turns allow) | [[Agent runtime turn]] |
| Workflow engine | LangGraph, generated from `TurnPolicy`; a checkpointer stores conversations in PostgreSQL | [[LangGraph]] |
| Models | LangChain chat models, one adapter per role, all on one connection to the LLM gateway, [[Agent LLM]]; each turn names a model and a thinking level | [[OpenAI-compatible API]], [[Reasoning effort]] |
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
[[AI agents and sandboxing]] · [[Agent patterns]] · [[Tool descriptions]] · [[LangGraph]] · [[LLM evaluation]] · [[Guardrails and prompt injection]] · [[Hexagonal architecture]] · [[Dependency injection]] · [[Architecture tests]] · [[Server-sent events]] · [[ASGI]] · [[Python web frameworks]] · [[Data validation with pydantic and msgspec]] · [[asyncio]] · [[Retry and backoff]] · [[OpenTelemetry]] · [[Database migrations]] · [[Access tokens and resource servers]] · [[Git flow]]

## Where it stands (2026-12-26)
- **Deployed:** 4.2.0, the version in homelab-infra's `gitops/releases/agent-runtime.yaml`. It calls [[Agent LLM]] with its own key and keeps no model list (4.0.0); each turn picks its model and thinking level (4.1.0: `thinking` in REST, `…/turn-options/v1/thinking` in A2A), passed on to the agents it asks; each turn reports the models that answered it, its own and its peers', as `answered_by` in SSE and `answeredBy` in A2A (4.2.0).
- Built on app chart 1.0.1. Seven agents from `agents/`, one pod each, all from the `agent-runtime` chart, each at `/api/agents/<name>` behind the role `agent:<name>`.
- **Conversations in PostgreSQL** (3.0.0): LangGraph's checkpointer and the `conversation` schema live in the agent's own database, kept per owner (the token's subject) and removed after `CONVERSATION_TTL`. There is no SQLite fallback: an agent that can't reach its database refuses to start.
- **Signed calls:** every API route checks a Keycloak access token; the agent calls the toolbox and its peers with its own client-credentials token ([[Access tokens and resource servers]]).
- **Telemetry** goes over OTLP to the [[Grafana Alloy|Alloy]] receiver named by `OTEL_EXPORTER_OTLP_ENDPOINT`, on pycraftcore 9.1.
- The supervisor answers what needs no data and delegates the rest over A2A with `delegate_tasks`, through pycraftcore's `a2a` client; `/v1/activity` reports what each agent is doing, for homelab-ui's Agents page.
- **README** rewritten for 3.x (2026-12-20): *Using agent-runtime* (how it answers, PostgreSQL storage, Keycloak, conversations and activity, configuration) and *Working on agent-runtime* (`make install`, `make migrate`, `make run`, release).
- Latest entry: see the [[Log]].
- **Repository:** [[agent-runtime]]. Evaluating it from outside is its own project, [[Agent evaluation]] (out of the runtime since 2026-11-15).
