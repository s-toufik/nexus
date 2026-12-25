---
type: log
date: 2026-12-25
projects: ["[[Agent LLM]]", "[[Agent runtime]]", "[[Homelab]]", "[[Homelab UI]]"]
tags: [log, agent-llm, agent-runtime, homelab, litellm, open-webui]
---

# 2026-12-25 agent-llm, the LLM gateway

## What we did
- **Before it (homelab-infra 2.6 to 2.10):** the chat moved to `https://ai.<tailnet>`; a LiteLLM gateway ran as the homelab chart `llm-gateway` in front of NVIDIA, Groq, Google and local models under 1B parameters, named `<provider>/<model>`, local ones last; Open WebUI got a Model menu per agent instead of one entry per agent and model, and speech through the gateway. agent-runtime 4.0.0 dropped its model catalog and `/v1/models`: the gateway owns the list, the names and the default; chat-bridge 2.1.0 passed the chosen model on.
- **The bug that started this:** picking `groq/gpt-oss-20b` gave a Nemotron answer. agent-runtime forced thinking off with NVIDIA's `chat_template_kwargs`; Groq refused the field, and the gateway fell back to NVIDIA without a word.
- **[[Agent LLM]] 1.0.1**, a new repository `agent-llm`: a hexagonal package on LiteLLM's official image. A catalog renders LiteLLM's configuration; `ThinkingHook` translates `reasoning_effort` for each provider attempt, fallbacks included ([[Agent LLM thinking on demand]]); a cron job keeps one key per client ([[Agent LLM client keys]]); a database for the admin UI, keys, spend and 30 days of logs, no prompts. 80 tests, 6 import contracts. 1.0.0's release stopped at the image scan (LiteLLM's image pins an old glibc); 1.0.1 upgrades the OS packages at build.
- **agent-runtime 4.1.0:** each turn has a `ModelChoice` (model, `Thinking`), from REST `thinking` or the A2A key `…/turn-options/v1/thinking`, sent as `reasoning_effort` and passed to the agents it asks; no provider field any more.
- **chat-bridge 2.2.0:** `agent_thinking` next to `agent_model`.
- **homelab-infra, in four releases without an outage:** 2.11 runs agent-llm next to the old gateway (the component of its keys, the console `llm-gateway`, a Platform card); 2.11.1 renames that component `agent-llm-keys`, because a component and an app named alike become one Argo CD Application, and makes the root chart refuse it; 2.12 moves Open WebUI (speech, the menu sync, a **Thinking** menu: Off, Low, Medium, High) and gives every agent its key, which the old gateway also accepts; 2.13 removes the old gateway.
- **Checked live:** every provider answers itself with thinking off and on (Groq gpt-oss 10 → 50 reasoning tokens, NVIDIA 0 → about 400, Google 0 → about 200, the local model wrong without thinking and right with it); the agents' own LangChain client streams through agent-llm with their key; both client keys registered; the admin UI behind Keycloak; every application Synced and Healthy.
- Drawings: [[Agent LLM - Gateway, keys and thinking.excalidraw]], [[Agent LLM - Before and after.excalidraw]]. Guides: [[Agent LLM guides]], [[Homelab - Use the LLM gateway]].

## What I learned
- [[Reasoning effort]]: providers disagree on how to switch thinking; a field one refuses can turn into a silent fallback to another model. Translate per provider attempt, and check who answered (`x-litellm-model-api-base`).
- [[LiteLLM]]: a model group with ordered deployments is a fallback chain; hooks run before routing and once per deployment.
- [[GitOps and Argo CD]]: Applications are named after their key, so two registries that share a name render one Application, and the last one wins.
- YAML 1.1 reads the key `off` as `false`: the catalog says `when_off`.

## Decisions
- The gateway is its own project; thinking is a request; one key per client; three releases for the cut-over ([[Agent LLM decisions]], [[Agent runtime decisions]], [[Homelab decisions]]).

## Next
- [ ] Sign in to Open WebUI, pick a model and **Thinking: High**, and ask the supervisor.
- [ ] Give the `agent-llm` repository the release bot's variable and secret, so a tag deploys by itself.
- [ ] Remove the old OpenBao entries no longer read.
- [ ] Refresh agent-runtime's README for its 3.x storage and sign-in.
