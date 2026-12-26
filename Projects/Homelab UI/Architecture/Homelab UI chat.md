---
type: architecture
project: "[[Homelab UI]]"
order: 3
tags: [homelab-ui, architecture, ai]
updated: 2026-12-26
---

# Homelab UI chat

> The chat is Open WebUI, a complete chat interface, at `https://ai.<tailnet>`. Its one connection is [[chat-bridge]], an [[OpenAI-compatible API]] in front of the agents: each agent is a model, each message one turn of the agent, and the token Open WebUI sends is the person's own, so every agent decides as it does for any caller.

Previous: [[Homelab UI state and streaming]] · Next: [[Homelab UI Tasker]]

**Do it:** [[Homelab - Talk with the agents]]

## The path of one message
```text
 browser ──► ai.<tailnet> (Tailscale Ingress) ──► open-webui-0           namespace chat
                                                    │ POST /v1/chat/completions
                                                    │ Authorization: Bearer <your access token>
                                                    │ X-OpenWebUI-Chat-Id: <chat id>
                                                    │ agent_model, agent_thinking (the menus)
                                                    │ agent_auto_approve (the Auto-approve toggle)
                                                    ▼
                                    chat-bridge.apps.svc/v1                namespace apps
                                                    │ POST /api/agents/<model>/v1/api2a
                                                    │ same token · request_id = chat id
                                                    │ model_name, thinking, auto_approve
                                                    ▼
                                    agent-<model>: checks audience homelab-api and role agent:<model>
                                                    │ SSE: status · progress · token · final (answered_by) · complete
                                                    ▼
                                    chat-bridge: status, progress → reasoning_content
                                                 token          → content
                                                 answered_by    → agent_answered_by on the last chunk
                                                    ▼
                                    Open WebUI: "Thinking", then the answer, then "Answered by <models>"
```

## Who you are, end to end
| Step | What carries it |
|---|---|
| Sign in | Keycloak client `open-webui` (confidential, PKCE), scopes `openid email profile groups` and `homelab-api` |
| Your Open WebUI account | `preferred_username` as name and as email (the realm's accounts have no address); admin when in `homelab-admins`, user in `homelab-users`, refused otherwise |
| The call to chat-bridge | the connection's `auth_type: system_oauth`: Open WebUI sends your access token and refreshes it with yours |
| The call to the agent | chat-bridge sends the same `Authorization` header on: it holds no credential of its own |
| The decision | the agent's `BearerTokenMiddleware`: audience `homelab-api`, role `agent:<name>` ([[Access tokens and resource servers]]) |

## What each part keeps
| Part | Keeps | Where |
|---|---|---|
| Open WebUI | accounts, chats, settings | PostgreSQL `open_webui` (with `vector`, which it needs at start), a 2 GiB volume for uploads |
| chat-bridge | nothing but a short cache of the agents' cards | memory |
| The agent | its conversation per account and chat id, 7 days | its own store ([[Agent runtime]]) |

## The settings that matter
- `ENABLE_PERSISTENT_CONFIG=false`: the environment homelab-infra sets is the configuration at every start; a change in Open WebUI's admin panel lasts until the next restart.
- `BYPASS_MODEL_ACCESS_CONTROL=true`: every signed-in person sees every agent; the agent refuses what the person's roles do not open.
- **Model and Thinking menus.** The cron job `open-webui-models-sync` writes two controls on every agent every 30 minutes: **Model**, from [[Agent LLM]]'s model list (the agent then calls that model), and **Thinking**, from `menus.thinking` in homelab-infra's `gitops/local/chat/values.yaml` (Off, Low, Medium, High). They reach chat-bridge as `agent_model` and `agent_thinking`.
- **Auto-approve and Answered by.** The same job installs two Open WebUI filters (functions of type filter, their code in homelab-infra's `gitops/local/chat/files/filters/`) and attaches them to every agent. **Auto-approve** is a toggle under the message box (`toggle = True`): switched on, its `inlet` adds `agent_auto_approve: true`, and the agent runs its plan without waiting for a yes. **Answered by** reads `agent_answered_by` from chat-bridge's last chunk in its `stream` hook and emits it as the message's status, so a fallback is visible. chat-bridge stays plain OpenAI plus two fields; only the filters know Open WebUI.
- **The sync's key** reaches only `/api/v1/models` and `/api/v1/functions` (`API_KEYS_ALLOWED_ENDPOINTS`); the job saves the menus first, then the filters.
- **Speech.** The microphone and read-aloud use agent-llm's `whisper` and `voice` with Open WebUI's own key.
- Title, tag, follow-up and autocomplete generation, web search and retrieval are off: each would be one more agent turn the person did not ask for.
- `ENABLE_FORWARD_USER_INFO_HEADERS=true` adds the chat id header that chat-bridge uses as the conversation.
- `CORS_ALLOW_ORIGIN` is the chat's own address: Open WebUI's default, `*`, would let any site open in the browser read its answers ([[CSRF]], and its CORS link).
- `STATIC_DIR` is on the volume: Open WebUI rewrites its static files at every start, and as a non-root user it can't write into its own code folder.

## Check yourself
1. Why can chat-bridge hold no secret at all?
> [!success]- Answer
> It never acts as itself: it passes on the caller's own token. The agents check that token's audience and roles, so what chat-bridge may do is exactly what the person may do, and a stolen chat-bridge pod has nothing to steal.
2. Open WebUI shows an agent that answers "no role". Is that a leak?
> [!success]- Answer
> No: the list of models is not a permission. The agent decides on the token, and the token has no `agent:<name>`. Hiding the model would only be cosmetic, and would need Open WebUI to know the realm's roles.
3. Why is title generation off?
> [!success]- Answer
> Open WebUI would call the model a second time after each first message to name the chat. Here a model is an agent: the call would be a full agent turn, with tools and the LLM, for a title.

## Go further
- [Open WebUI: environment variables](https://docs.openwebui.com/getting-started/env-configuration).
- [OpenAI: chat completions streaming](https://platform.openai.com/docs/api-reference/chat-streaming).
