---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page, ai]
updated: 2026-12-24
---

# Homelab UI page - Chat

> **Address** `https://chat.<tailnet>`, for `homelab-users` and `homelab-admins` · **talks to** [[chat-bridge]], which calls each agent with your token · **runs** Open WebUI, in the namespace `chat`
> A Claude-like chat with the homelab's agents: pick an agent as the model, ask, watch its progress as its thinking, read the answer. Conversations are kept by Open WebUI, per account.

## What is what
```text
 ┌──────────────┬──────────────────────────────────────────────────────┐
 │ + New chat   │  [ supervisor ▾ ]                                    │ ②
 │              │                                                      │
 │ Today        │  you: Compute 2 to the power of 20 with Python       │
 │  · Powers…   │                                                      │ ①
 │  · Recipe…   │  ▸ Thought for 12 seconds                            │ ③
 │              │    Formulating a plan · coder: running python …      │
 │              │                                                      │
 │              │  2 ** 20 is 1048576.                                 │ ④
 │              │                                                      │
 │ you ▾        │  [ Send a message                              ↑ ]   │ ⑤
 └──────────────┴──────────────────────────────────────────────────────┘
```

| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Conversations | Your chats, kept by Open WebUI in its own PostgreSQL database. |
| 2 | Model | One per agent that answers (supervisor, coder, …), with the agent's description. An agent your account has no role for answers "no role". |
| 3 | Thinking | The agent's `status` and `progress` events, folded once the answer comes. |
| 4 | Answer | The agent's tokens as they arrive. |
| 5 | Composer | One message is one turn of the agent, in the conversation of this chat. |

## Use it to
Ask an agent to do or explain something, in a familiar chat, on a computer or a phone.

## How it works
Signing in goes to Keycloak (client `open-webui`, PKCE); `homelab-admins` become Open WebUI admins, `homelab-users` users, anyone else is refused. The one connection is chat-bridge, with `auth_type: system_oauth`: Open WebUI sends your own access token, which carries the audience `homelab-api` and your roles. chat-bridge sends it on to `agent-<name>`'s `api2a` with the chat's id as the conversation, and turns the event stream into OpenAI chunks ([[Homelab UI chat]]). Open WebUI's own extras that would call the model behind your back — titles, tags, follow-ups, autocomplete, web search, retrieval — are off.

## Try it
1. ✋ Pick `supervisor`, ask *"Compute 2 to the power of 20 with Python"* → its plan and the coder's run as thinking, then the answer.
2. 👀 Open the chat from Platform's **Apps** → no second sign-in while the Keycloak session lasts.
3. 👀 Ask an agent your account has no role for → "no role".

Back to [[Homelab UI pages]].
