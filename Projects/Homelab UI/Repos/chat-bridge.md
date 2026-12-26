---
type: repository
project: "[[Homelab UI]]"
repo: https://github.com/<owner>/chat-bridge
language: Python 3.14 (FastAPI, pycraftcore)
status: active
tags: [repository, homelab, homelab-ui, ai]
updated: 2026-12-26
---

# chat-bridge

> The homelab's agents as an [[OpenAI-compatible API]], for Open WebUI: each agent is a model, and a chat completion is one agent turn, its progress streamed as reasoning and its answer as content. It holds no credential: the caller's own token goes to the agent, which checks its role. Deployed on the [[Homelab]] in `apps`, reached only from the namespace `chat`.

```text
 Open WebUI ── POST /v1/chat/completions ──► chat-bridge ── POST /api/agents/<name>/v1/api2a ──► agent-<name>
              Authorization: your token        StreamReply     same token, request_id = chat id
              X-OpenWebUI-Chat-Id              │                     │ SSE: status, progress, token,
              stream: true                     ◄─────────────────────┘      final, error, complete
              ◄── data: {"choices":[{"delta":{"reasoning_content" | "content"}}]} … data: [DONE]
```

## What it serves
| Route | Does |
|---|---|
| `GET /v1/models` | one model per agent whose card answers (`/.well-known/agent-card.json`), with its description; an agent that does not answer is left out |
| `POST /v1/chat/completions` | the last user message as one turn of the agent named by `model`, in the conversation `X-OpenWebUI-Chat-Id`; `agent_model` and `agent_thinking` (`none`, `low`, `medium`, `high`; another is `422`) go to the agent as its model and thinking, `agent_auto_approve: true` lets it run its plan without asking; streamed when `stream` is true, whole otherwise |
| `/actuator/health` | the process |

| Agent event | Becomes |
|---|---|
| `status`, `progress` | `reasoning_content`: Open WebUI shows it as the agent's thinking |
| `token` | `content` |
| `final` | the end of the answer; its `answered_by` becomes `agent_answered_by` on the last chunk (or the whole answer) |
| `error`, a refusal (401, 403) | an OpenAI error, with the agent's reason (`no role`) |

## How it's built
```text
 src/bootstrap/   configuration · di · FastAPI: chat router, completion presenter, OpenAI schemas and errors
 src/chat/        domain (Agent, BearerToken, ChatTurn, Progress, AgentEvent, Reply, ReplyPart)
                  application (ListAgents, StreamReply; ports AgentDirectory, AgentGateway)
                  adapter (AgentUrls, AgentCardDirectory with a card cache, Api2aGateway over httpx)
```

- Settings: `AGENT_URL` (`http://agent-{name}.apps.svc/api/agents/{name}`), `AGENTS`, `CARD_TTL_SECONDS`, the connect and read timeouts.
- A heartbeat comment every few seconds keeps proxies from closing a quiet stream ([[Server-sent events]]).
- Import-linter contracts, ty, ruff and pytest in `make check`; built on [[pycraftcore]].

## How it runs and ships
- Locally: `make install`, `make run` (port 8006), with the agents port-forwarded.
- Released like every app; its NetworkPolicy admits the namespaces `chat` and `monitoring` ([[Homelab - Release an app]]).

## Knowledge it uses
[[OpenAI-compatible API]] · [[Server-sent events]] · [[Hexagonal architecture]] · [[Access tokens and resource servers]]
