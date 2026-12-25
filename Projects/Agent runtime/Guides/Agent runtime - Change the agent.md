---
type: guide
project: "[[Agent runtime]]"
tags: [guide, agent-runtime]
updated: 2026-12-25
---

# Agent runtime - Change the agent

> Where to edit for each kind of change: routing, a step, a prompt, a request option, a route, a step, a model role, a source of tools.

**Where:** on your Mac, in `agent-runtime` · **All guides:** [[Agent runtime guides]]

| To change | Edit |
|---|---|
| When a step follows another | `TurnPolicy` (and a condition in `conditions.py`); the graph follows |
| What a step does | Its handler in `application/step/` |
| What a model is told | For one agent: `agents/<name>/prompts/<step>.md`; for every agent without its own: the generic templates in `adapter/outbound/llm/langchain/prompts/` |
| Which routes an agent's turns take, which tools it sees, who it may call | `turns`, `tool_scope`, `peers` in `agents/<name>/agent.yml` ([[Agent runtime agents]]) |
| A new agent | [[Agent runtime - Add an agent]] |
| What the client sees for a step | `adapter/inbound/web/stream/sse_presenter.py` |
| A LangGraph-only feature for one step (interrupt, subgraph) | Override `work` in that step's node in `adapter/outbound/langgraph/node/` |
| A new request option | `AgentRequestSchema` (`bootstrap/application/fastapi/schema/`) → `AgentRequest` → `TurnOptions`, read in the domain |
| A new route | A function in a router of `bootstrap/application/fastapi/router/`, listed in `fastapi_api.py`. A service it needs comes in as a provider (`Callable[[], Service]`) given by the container in `create_agent_application` |
| Which task state an outcome gives an A2A client | `TaskState.of` in `domain/a2a/task_state.py` |
| A new step | A `Step` value, a handler in `application/step/`, a node class in `langgraph/node/` listed in `NODE_TYPES`, the handler in `WorkflowDI.steps`, and its rows in `TurnPolicy` |
| A new model role | A LangChain adapter behind the step's port, given `ChatModels` in `WorkflowDI`, that calls `for_model(turn.model)` |
| A new model | Not here: one line in [[Agent LLM]]'s catalog ([[Agent LLM - Add a model, a provider or a client]]) |
| A new source of tools | A connector in `connector/mcp.yml` (see [[Agent runtime - Configure it]]); a non-MCP source is a new adapter behind the `ToolCatalog` and `ToolExecutor` ports |

After any change: [[Agent runtime - Test and check]].

## Why it works
- [[Agent runtime turn]] — the routing table and how the graph follows it.
- [[Agent runtime layers]] · [[Hexagonal architecture]] · [[LangGraph]]
