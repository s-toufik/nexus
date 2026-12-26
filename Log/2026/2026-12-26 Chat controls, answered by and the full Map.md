---
type: log
date: 2026-12-26
projects: ["[[Agent LLM]]", "[[Agent runtime]]", "[[Homelab]]", "[[Homelab UI]]"]
tags: [log, agent-llm, agent-runtime, chat-bridge, homelab, homelab-ui, open-webui]
---

# 2026-12-26 Chat controls, answered by and the full Map

## What we did
- **[[Agent LLM]] 1.1.0:** a hook adds `x-agent-llm-model`, the catalog name of the model that answered, to every chat answer, streamed or not.
- **[[Agent runtime]] 4.2.0:** each turn records the models that answered it, from that header on each gateway call and from `answeredBy` in its peers' answers, and reports them as `answered_by` on the final event (SSE) and `answeredBy` in the A2A status.
- **[[chat-bridge]] 2.3.0:** reads `agent_auto_approve` and passes it on as the turn's `auto_approve`; puts `agent_answered_by` on the last chunk of an answer.
- **[[Homelab]] 2.14.0:** two Open WebUI filters, kept in the `chat` chart and installed by the menu sync on every agent: **Auto-approve**, a toggle under the message box, and **Answered by**, the models shown as the message's status. 2.14.1: the sync's API key also reaches `/api/v1/functions`, and the job saves the menus before the filters, after 2.14.0's first sync was refused with a 403.
- **The Map**, homelab-infra 2.15.0 and [[Homelab UI]] 4.1.0: every component declares its boxes and arrows in its registry entry; the helper adds databases, topics, secrets, telemetry and sign-ins, and fails the render on a broken arrow; the page draws lanes, an Observability band, groups, seven kinds of arrows and a search ([[Homelab UI page - Map]]). The components' database list moved from the `postgres` chart into the registry.
- **Checked live:** the agents' pods ask agent-llm and get `x-agent-llm-model: groq/gpt-oss-20b`, whole and streamed; the menu sync logged the seven agents, then both filters, updated; every application Synced and Healthy.
- Drawings: [[Homelab - Chat and LLM gateway.excalidraw]], [[Homelab - Chat controls and answered by.excalidraw]], [[Homelab - Service map.excalidraw]].

## What I learned
- Open WebUI: an API key reaches only the routes in `API_KEYS_ALLOWED_ENDPOINTS`; a filter with `toggle = True` runs only when switched on, and a model's filter ids that name no active filter are skipped, so a model can be given them before the filters exist.
- [[LiteLLM]]: the proxy rewrites `model` in streamed chunks to the name asked for, so the model that answered must travel in a header.
- [[asyncio]]: a ContextVar holding a list follows one turn through every call LangChain makes, without a parameter.
- [[Helm]]: `fail` in a helper turns a broken reference into a failed render, so `make check` catches it.
- [[YAML and templating]]: a plain value containing `: ` or a `,` inside flow style must be quoted.

## Decisions
- The model that answered goes in a header; a turn reports its models; chat controls are Open WebUI filters on a plain OpenAI bridge; every component draws itself on the Map ([[Agent LLM decisions]], [[Agent runtime decisions]], [[Homelab UI decisions]], [[Homelab decisions]]).

## Next
- [ ] Sign in to Open WebUI, switch **Auto-approve** on, ask an agent for a task with steps, and read **Answered by** under the answer.
- [ ] Open the portal's Map, press **Telemetry** and pick `agent-llm`.
- [ ] Cache the schemas kubeconform downloads in homelab-infra's CI.
