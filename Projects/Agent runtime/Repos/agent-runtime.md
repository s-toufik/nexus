---
type: repository
project: "[[Agent runtime]]"
repo: https://github.com/s-toufik/agent-runtime
language: Python 3.14
status: active
tags: [repository, agent-runtime]
updated: 2026-12-25
---

# agent-runtime

> The agent service: a FastAPI API over a hexagonal core, LangGraph and LangChain behind ports; one runtime, many agents (`agents/<name>/`). Its evaluation lives in [[agent-evaluation]].

## Layout
| Path | What it holds |
|---|---|
| `src/agent_runtime/domain/` | `Conversation`, `Turn`, value objects, `TurnPolicy` |
| `src/agent_runtime/application/` | `HandleMessage`, step handlers `*_step.py`, ports |
| `src/agent_runtime/adapter/inbound/web/` | `StreamAgentController`, `SsePresenter` |
| `src/agent_runtime/domain/a2a/` | `TaskState`, `TaskUpdate`, `A2aTaskRequest`, `AgentProfile` (no SDK) |
| `src/agent_runtime/adapter/inbound/a2a/` | `A2aAgentExecutor` (the a2a-sdk's `AgentExecutor`), `A2aTaskPresenter`, `agent_card` |
| `src/agent_runtime/adapter/inbound/exception/`, `turn_status.py` | Shared by the inbound adapters: `ServerAtCapacityException`, step labels |
| `src/agent_runtime/adapter/outbound/llm/` | LangChain adapters per role, prompts, `ChatModels` (the gateway's chat clients) |
| `src/agent_runtime/adapter/outbound/tool/` | MCP discovery and calls (`Toolbox`) |
| `src/agent_runtime/adapter/outbound/langgraph/` | Graph nodes, edges from `TurnPolicy`, state codec, checkpointer |
| `migrations/` | SQL migrations of the `conversation` schema, applied by `make migrate` and by the chart's PreSync Job |
| `src/bootstrap/` | Settings, `di/` (`ToolsDI`, `LlmGatewayDI`, `StorageDI`, `WorkflowDI`, `A2aDI`, composed by `AgentDI`), container, `create_agent_application`, the FastAPI API (`router/`, `schema/` in pydantic) |
| `agents/` | One folder per agent: `agent.yml`, `prompts/<step>.md` |
| `config/` | `root.yml`, `<env>/connector/`, `operation/`, `server/` |
| `tests/` | Unit and scenario tests (two runners); the import contracts live in `.importlinter`, at the root |
| `devops/docker/Dockerfile`, `devops/helm/values.yml` | The image (Granian on 8000), and the values the chart is built with: port, environment, the in-cluster addresses of the model server, the toolbox and the peers |

## How it runs
`make run` locally (Granian on `localhost:8001`), `make image` for the image; on the homelab, Argo CD deploys the `agent-runtime` chart once per agent — [[Agent runtime - Release a version]].

## Make targets
`help install lock format lint imports typecheck test check migrate run image hooks`

## Knowledge it uses
[[Hexagonal architecture]] · [[LangGraph]] · [[pycraftcore]] · [[Server-sent events]] · [[uv and pyproject]]
