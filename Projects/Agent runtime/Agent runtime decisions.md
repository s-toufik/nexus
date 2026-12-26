---
type: decisions
project: "[[Agent runtime]]"
tags: [agent-runtime, decisions]
updated: 2026-12-26
---

# Agent runtime decisions

Newest first.


## A turn reports the models that answered it (2026-12-26)
- **Context:** the gateway names the model that answered each call (`x-agent-llm-model`); a turn makes several calls, and a supervisor asks other agents.
- **Decision:** an httpx response hook on the gateway's client records each model into the turn's `AnsweredByRecorder` (a ContextVar holding a list, scoped by the workflow runner); peers' models come from their last status update's `answeredBy`. The turn reports them as `AnsweredBy` on the final event: `answered_by` over SSE, `answeredBy` over A2A.
- **Why:** the recorder is a port, so the domain knows only `AnsweredBy`; the ContextVar follows the turn through LangChain's calls without threading a parameter through them.
- **Consequences:** `model` in the final event stays the model asked for; `answered_by` is who answered.

## Thinking is chosen per turn (2026-12-25)
- **Decision:** 4.1.0 gives each turn a `ModelChoice`: a model name and a `Thinking` level (`none`, `low`, `medium`, `high`). The REST request's `thinking` and the A2A key `…/turn-options/v1/thinking` set it; otherwise the `llm` operation's `reasoning_effort` (`none`). It goes to the gateway as the standard `reasoning_effort`, and to the agents the turn asks. The provider-specific `extra_body` is gone.
- **Why:** the user turns thinking on per message (Open WebUI's Thinking menu). Forcing it off with NVIDIA's template field broke Groq, which refused it, and every Groq call fell back silently to NVIDIA.
- **Alternatives:** a thinking setting per agent (no per-message choice); provider fields in the runtime (the runtime would know providers again).
- **Consequences:** the chat client is cached per model and level; translating the level per provider is [[Agent LLM]]'s job ([[Agent LLM thinking on demand]]).

## The gateway owns the models (2026-12-24)
- **Decision:** 4.0.0 removed the model catalog, `GET /v1/models`, the pinned steps (`operation/agent.yml`), the providers `homelab_llm_provider` and `nvidia_llm_provider`, and `model` in `agent.yml`. One connector, `llm_gateway` (`LLM_GATEWAY_URL`, `LLM_GATEWAY_API_KEY`), and the `llm` operation's defaults remain.
- **Why:** the user wants the gateway to own the list, the names and the availability, and the runtime only to use them; two lists drifted.
- **Consequences:** a model is added in the gateway's catalog only; the card's turn-options extension lists no models; the earlier decision "An agent may fix its model" no longer holds.

## Conversations in PostgreSQL, no fallback (2026-12-17)
- **Decision:** 3.0.0 keeps conversations in the agent's own PostgreSQL database: LangGraph's `AsyncPostgresSaver` for the graph state, and a `conversation` schema (transcripts and exchanges, created by `migrations/`) for what the user sees, both keyed by the conversation id and owned by the token's subject. A2A tasks stay in PostgreSQL. MongoDB, the SQLite fallback and `STORAGE_FALLBACK` are gone: an agent that can't reach its database refuses to start (`StorageUnavailableException`).
- **Why:** the rebuilt homelab runs one PostgreSQL (CloudNativePG) with a database per app and no MongoDB; one store for conversations and tasks means one backup, one set of credentials from OpenBao, and replicas that always share the same state.
- **Consequences:** supersedes "Conversations in MongoDB, SQLite fallback" and "Storage fallback is a switch" below. A local run needs a PostgreSQL database and `make migrate` ([[Agent runtime - Run it locally]]).

## Storage fallback is a switch, not always-on (2026-12-05)
- **Decision:** `STORAGE_FALLBACK` (default `true`) decides what a missing or unreachable MongoDB/PostgreSQL does: `true` falls back to a local SQLite file with a warning; `false` raises `StorageUnavailableException` and refuses to boot. The Helm values set it `false`.
- **Why:** a single replica should keep working from a local file when its database is down — the original point of the SQLite fallback. But several replicas behind one Service must never each fall back silently: that would split conversations and A2A tasks across files only one replica can see. Refusing to boot is safer than serving from a private file nobody else's replica, or `CancelTask`/`SubscribeToTask` from another replica, can reach.
- **Consequences:** `VersionedTaskStore` and `TaskEventStream` (with delegating wrappers chosen at boot, same pattern as the task store) let any replica answer `GetTask`, `ListTasks`, `CancelTask` and `SubscribeToTask` for a task another replica is running. `RunningTurn` replaces the old "cancel on client disconnect" path so a turn cleans up — its peers' delegated tasks included — exactly once, however many times the web server's own cancellation reaches the controller.

## The supervisor sees its agents in its prompts
- **Decision:** the plan and act steps get the agents last found (`PeerDirectory`, filled from their A2A cards every minute) and fill `{agents}` (`prompts/agent_roster.py`): each agent's name, description and skills, and nothing for an agent without peers. The supervisor's `plan.md` and `act.md` use it. `delegate_tasks`'s description no longer holds the list; its schema still limits `agent` to the names found.
- **Why:** the list was in `delegate_tasks`'s description, but every prompt shows a tool by its first sentence. The planner saw "Hand tasks to other agents." and the names, never who does what ([[Tool descriptions]]).
- **Alternatives:** a discovery tool, `list_agents` (tools run only in an approved plan: an approval before the real plan, and no direct answer to "which agents can you call?"); whole descriptions in the catalogues (every tool would pay for one tool's list); the list in the understand step too (a direct answer already escalates through `request_plan`).
- **Consequences:** `Planner.plan` and `Actor.act` take `peers`; `PlanStep`, `ActStep` and `WorkflowDI` get the `PeerDirectory`. Every agent's description is now in each supervisor plan and act prompt, so descriptions should stay short.

## How to use a tool is in its description
- **Decision:** the generic plan and act prompts name no toolbox tool. The `python_executor` paragraphs and example are gone, replaced by one tool-neutral line: heavy work goes to the tool whose description says it keeps results out of the context.
- **Why:** the same guidance lived in the toolbox's description and twice in the runtime, had drifted (a Confluence example), and every agent paid for it, even those without the tool.
- **Alternatives:** a short hint kept in the prompts (two sources again).
- **Consequences:** the tool's lead sentence must carry the choice on its own, since catalogues show only that ([[Agent toolbox decisions]]).

## MCP through pycraftcore's ports
- **Decision:** `McpTool` and `McpToolProvider` use pycraftcore's `McpClient` port (`pycraftcore.mcp`: `RemoteTool`, `CallResult`, `McpUnavailableException`). `ToolsDI` builds one `SdkMcpClient` (`pycraftcore.mcp_sdk`) per connector, with its `mcp` operation's headers. The session factories and `RefreshPolicy` are gone; `ToolSource` takes pycraftcore's `McpRefresh`. Tests check that nothing under `src/agent_runtime/` imports `mcp` or `pycraftcore.mcp_sdk`, and that only `tools_di.py` does in bootstrap.
- **Why:** agent-runtime and agent-toolbox each had their own MCP client code (transport, retries, auth, request-id headers, the cancellation fix). One implementation in [[pycraftcore]] serves both, and the SDK is one line of wiring.
- **Alternatives:** keep each service's client (two copies of every fix); a port in each service (the same port written twice).
- **Consequences:** needs pycraftcore 7.1.0, whose models moved to `pycraftcore.application_configuration.model`. The direct `mcp` and `httpx2` dependencies gave way to the `mcp_sdk` extra.

## `src` is a folder, not a package
- **Decision:** `src/__init__.py` is gone. Name, version and authors come from `bootstrap/application/application_metadata.py`, read from the installed package; `DEPLOYMENT_ENVIRONMENT` is a `ProcessSettings` field. A test checks that nothing imports `src`.
- **Why:** importing `src` mixed the source folder into the package names, loaded `.env` as a side effect of an import, and made `ty` read the installed copy instead of the checkout.

## Cleanup after the agents: one name, one source
- **Decision:** five cleanups at once. (1) Everything per agent comes from its name: MongoDB database `agent_{agent}` and tasks table `tasks_{agent}` in `operation/database.yml`, peer connectors built from `peers` and one template `agent_peer`; `DB_MONGO_CHECKPOINT_NAME`, `A2A_TASKS_TABLE` and the seven `agent_<name>` connectors are gone. (2) The short A2A metadata keys `model` and `autoApprove` are gone. (3) `ProcessSettings.role`, the self connector named `agent-runtime` and `A2A_MODEL` are gone. (4) The evaluation moved to its own repository, [[agent-evaluation]], with its own `ChatOpenAI` judge. (5) The guardrail is `TurnShape.screen`.
- **Why:** adding agents had left the name in five places, leftovers of the single-agent version, and a 4,000-line tool inside the runtime that only borrowed its LLM client.
- **Alternatives:** a rewrite (the layers were sound and 655 tests held the behaviour); keeping `A2A_MODEL` (a fifth level in the model order, now covered by `model` in `agent.yml`).
- **Consequences:** an agent's values file in homelab-infra only says `AGENT`; the names are the same as before, so no data moves. The a2a-sdk's table model is created once per table name (`database_task_store`), so several stores of one table can exist in a process.

## An agent may fix its model, in `agent.yml` (replaced 2026-12-24)
- **Decision:** an optional `model` in `agents/<name>/agent.yml`; `AgentModels` (application layer) wraps the server's model catalog: every turn of that agent runs on it, and its listing (`/v1/models`, the card's turn options) shows only it. The server's pinned steps still win for their step; a model no provider serves stops the agent at boot. The card's `defaultModel` is now always a listed model (an unlisted `A2A_MODEL` gives way to the first listed).
- **Why:** some agents need a given model (a fast one for kitchen, a code model for coding), and the supervisor passes its own model to every agent it calls: a request alone can't keep an agent on its model.
- **Alternatives:** a default only (any request, the supervisor's included, would override it); a model per step in `agent.yml` (not needed yet; the server's pins cover steps); the model in the card only (the card describes the agent, it doesn't configure it).
- **Consequences:** `ModelRegistry` gained `model_for(requested)`; the UI's model menu shows one model for such an agent.

## The guardrail is set per agent, in `agent.yml`
- **Decision:** `guardrail: true|false` in each `agents/<name>/agent.yml` decides whether the agent screens its plans; it defaults to `true`, and every folder says it. The `GUARDRAIL_ENABLED` variable is gone (the chart set it to `true` for every pod).
- **Why:** how much an agent is checked belongs to what the agent is, like its tool scope. The agents the supervisor calls run auto-approved, so their own screening is the only check of the steps they actually run.
- **Alternatives:** keep the variable and set it per release in homelab-infra (the agent's safety would live away from the agent); both, the variable overriding (two sources of truth).
- **Consequences:** a local run screens as its folder says; turning screening off is a reviewed change in the folder, not a deployment setting.

## A supervisor instead of an orchestrator and a chat agent
- **Decision:** `agents/supervisor/` replaces `orchestration` and `chat`: turns `direct, clarify, plan, review`, `tool_scope: none`, peers the six specialists. It answers from general knowledge what needs no data, and plans `ask_agents` calls for what needs the homelab's data or tools. Seven agents.
- **Why:** the orchestrator couldn't answer directly, so "hello" or "what is a probe?" became a plan to approve, then a call to chat: an extra pod, an extra model call and a wait for nothing.
- **Alternatives:** keep both (the cost above); give the orchestrator `direct` and keep chat as a peer (nobody calls it).
- **Consequences:** approval still covers every delegation: a direct turn only offers `request_plan`, never `ask_agents`. `AGENT` defaults to `supervisor`; on the homelab `agent-supervisor` takes `:8000` and `/api/agent`.

## One runtime, many agents
- **Decision:** an agent is a folder, `agents/<name>/` (identity, skills, `tool_scope`, `turns`, `peers`, `routes`, `prompts/<step>.md`), read like `config/` with pycraftcore's `OmegaTreeReader`; `AGENT=<name>` picks it, one process (one pod) per agent. Eight to start: orchestration, chat, observation, analysis, coding, security, kitchen, travel.
- **Why:** one codebase to fix and one image to build; each agent is a small reviewable folder. A pod each keeps their conversations, tasks, tools, restarts and logs apart.
- **Alternatives:** one service per agent (the same code copied eight times); several agents in one process (shared memory, models and failures; each agent's paths in config were kept for it, but a pod each made them rarely needed). The folder was first called `skills/`, but an A2A *skill* is one capability on a card, so `agents/` it is.
- **Consequences:** `HOMELAB_ASSISTANT` and `AgentProfile` are gone; the card comes from the folder. Each agent names its own MongoDB database and A2A tasks table when they share the servers.

## Prompts per agent, checked at boot
- **Decision:** a `PromptBook` gives each step the agent's `prompts/<step>.md`, else the generic template in `langchain/prompts/`; the generic ones say `You are {identity}` (the agent's description). Each prompt's `{placeholders}` must be known to its step, and the ones the step can't work without must be there.
- **Why:** agents differ most in what they're told, and a broken template should stop the pod, not fail the first user.
- **Alternatives:** whole prompts in YAML (escaping and multi-line pain); only a persona line per agent (the orchestrator needs a different plan prompt altogether).

## Turn shapes: allowed routes, not a graph in YAML
- **Decision:** `turns` lists routes the code knows (`direct`, `clarify`, `plan`, `review`); `TurnPolicy(shape)` keeps their rows and the graph only the steps they reach. A test walks every shape.
- **Why:** routes need conditions in code; a YAML graph could leave a step without a way out.
- **Consequences:** an agent without `plan` is never offered `request_plan`; one without `direct` plans what it would have answered (the orchestrator then hands it to chat).

## Delegation is one tool, `ask_agents`
- **Decision:** the orchestrator's peers become one tool built from their A2A cards; one call holds several `{agent, message}` requests run at the same time; later plan steps make calls serial. Peers run auto-approved: approving the orchestrator's plan covers them.
- **Why:** a plan step makes exactly one tool call, so one tool per agent couldn't call two at once; reusing the plan → act → run tools machinery keeps approvals, budgets and review as they are. Peers join and leave through the tool refresher, like MCP servers.
- **Alternatives:** a new DELEGATE step (a second way to run work); each peer's plan sent up for approval (one approval per agent and more round trips).

## `/v1/stream` is `/v1/api2a`
- **Decision:** the streaming route is `routes.api2a` (default `/v1/api2a`, *API to agent*), beside `/a2a` (agent to agent); `GET /v1/agents` lists the agents for a client's picker.
- **Consequences:** homelab-ui and the evaluation moved with it; the old path answers 404.

## Routing as a table, LangGraph generated from it
- **Context:** an agent's control flow (when to plan, review, retry, stop) is where most bugs and surprises live.
- **Decision:** one ordered table, `TurnPolicy`, of (after, condition, next); the LangGraph edges are generated from it; a test checks they match.
- **Why:** the rules fit on one screen, are testable without a model, and the engine can be swapped (scenarios run on LangGraph and a plain loop).
- **Alternatives:** edges written in LangGraph directly (rules scattered in graph code, tied to the library); a single ReAct loop (no plans, no approval, hard to bound).

## Plans before tools, approved by the user
- **Decision:** any request that needs tools first produces a plan; it runs after "yes", or at once with `auto_approve`.
- **Why:** visible intent before action; a natural point for the guardrail; the user stays in control.
- **Consequences:** one extra round trip for tool work; `awaiting_approval` outcome in the API.

## Self-review with a bounded retry
- **Decision:** answers that aren't plain direct answers are reviewed against the request; a rejection sends feedback for at most `max_reflection_retries` rewrites, within the step budget.
- **Why:** catches answers that ignore part of the request; the bound keeps cost and latency finite.

## Hexagonal layers, enforced by import contracts
- **Decision:** domain and application free of LangChain, LangGraph, MCP, web frameworks; adapters at the edge; import-linter contracts in `.importlinter` (since 2026-12-11; before, `tests/architecture/test_boundaries.py`).
- **Why:** frameworks in AI move fast; the agent's logic shouldn't move with them.

## Streaming over SSE, events with an outcome
- **Decision:** `POST /v1/stream` answers SSE with `status`, `token`, `final` (+ metadata, outcome), `error`, `complete`; heartbeats every 15 s.
- **Why:** the user sees progress and the first words at once; the outcome lets clients render plans, questions and errors differently.
- **Alternatives:** WebSockets (two-way, heavier through proxies); one JSON response (long silent wait).

## FastAPI instead of Litestar
- **Decision:** the API is FastAPI, built with `pycraftcore.web_fastapi`: pydantic schemas, routers built from providers, the OpenTelemetry FastAPI instrumentation. Invalid bodies now get FastAPI's 422 (Litestar answered 400).
- **Why:** the official A2A SDK mounts its routes on FastAPI, so `/a2a` can use it without a second framework. The [[Web framework benchmark]] showed the speed difference doesn't matter here.
- **Alternatives:** stay on Litestar and mount the SDK's Starlette app inside it (two frameworks, two error and tracing stacks); stay on Litestar with a hand-written A2A server (what we had: spec guesses to maintain).

## A2A with the SDK, rules in `domain/a2a`
- **Decision:** `POST /a2a` speaks [[Agent2Agent protocol|A2A]] 1.0 through the official `a2a-sdk` (`DefaultRequestHandler`, its database task store, JSON-RPC routes, 0.3 compatibility). Our code is split by layer: `domain/a2a/` (task states and the rule from an `Outcome`, `TaskUpdate`, `A2aTaskRequest`, `AgentProfile`), `RunA2aTask` in the application (runs `HandleMessage`, reports `TaskUpdate`s), and in `adapter/inbound/a2a/` the SDK's `AgentExecutor`, a presenter and the card. `contextId` is the conversation.
- **Why:** minimal maintenance: the SDK follows the spec and does the protocol work; we keep only the rules, which stay plain Python and testable without the SDK. A boundary test keeps the SDK and protobuf out of the domain and the application.
- **A2A settings in their own connector and operation:** `connector/a2a.yml` (`a2a_self`: the URL the card announces, binding `JSONRPC`, refused otherwise) and `operation/a2a.yml` (the default model), from pycraftcore 6.0.0, instead of the ASGI server's `parameters`. The task store's table and TTL come from the chosen database operation (`a2a_tasks_postgresql` or `a2a_tasks_sqlite`); the retention purges that table, and doesn't run without a `ttl`.
- **Turn options in the card:** the agent's own options (model, auto-approve) are an A2A extension in `capabilities.extensions`, `https://github.com/s-toufik/agent-runtime/a2a/turn-options/v1`, with `required: false`. Its `params` (models, default model) are filled when the card is served, from `DescribeA2aOptions`, the same rule `RunA2aTask` uses for the default, so the card and the turn can't disagree. The protocol's own fields (message, ids, version) stay out of the card: every A2A client knows them. The metadata keys carry the extension's URI, as the spec suggests; the short `model` / `autoApprove` stay accepted. The SDK doesn't send back which extensions were activated, so the options are read whether or not the client names the extension; their values are type-checked.
- **Task storage:** the SDK's `DatabaseTaskStore` on a SQLAlchemy engine from [[pycraftcore]]: PostgreSQL when reachable at boot, else SQLite next to the conversation checkpoint. Tasks survive a restart; `TaskRetention` deletes those not updated for `A2A_TASK_TTL` (a week, like the conversations). The handler is built before boot, so it reaches the chosen store through `DelegatingTaskStore`. The TTL isn't announced in the agent card: it has no field for it, and a client meets it as `TaskNotFoundError`.
- **Alternatives:** the hand-written JSON-RPC server it replaced (its stream format was a guess); the SDK with no domain package (the outcome-to-state rule would live in an adapter); tasks in memory, capped by count (what we had: lost on restart); tasks in MongoDB (the SDK has no MongoDB store, so we'd maintain one).

## Wiring split by kind
- **Decision:** `bootstrap/di/` has one wiring class per kind (`ToolsDI`, `ModelsDI`, `StorageDI`, `WorkflowDI`, `A2aDI`), each taking its dependencies in its constructor; `AgentDI` only composes them and builds the use cases.
- **Why:** one 370-line class mixed tools, models, storage and the graph; each part can now be read and tested alone, and its dependencies are visible in its constructor.
- **Alternatives:** mixins sharing `self` (shorter, but each needs attributes it doesn't declare); one class per adapter (too fine for wiring).

## Conversations in MongoDB, SQLite fallback
- **Decision:** LangGraph checkpointer on MongoDB; SQLite when MongoDB is unreachable.
- **Why:** conversations are documents; local runs need no database server.

## Delegation is `delegate_tasks`, and delegated work is visible (2026-11-16)
- **Decision:** `ask_agents` ({agent, message}) is renamed `delegate_tasks` ({agent, task}). Peers are asked with A2A streaming; each agent publishes its plan, tool calls and delegations as `progress` (A2A `working` status metadata, SSE `progress` event), and the supervisor forwards a peer's progress under the peer's name.
- **Why:** a person should see which agent works on what, its plan steps and tool calls, and agents working in parallel, as Claude shows its sub-agents.
- **Consequences:** release agent-runtime and homelab-ui together; earlier sections above keep the old name as it was then. See [[2026-11-16 Agent progress, delegate_tasks]].
