---
type: project
status: active
started: 2026-12
repos: [agent-llm]
tags: [project, agent-llm, ai, llm]
updated: 2026-12-26
---

# Agent LLM

> The homelab's LLM gateway: one OpenAI-compatible address in front of NVIDIA, Groq, Google and the local models. It owns the model list, the names, the default and the fallbacks, lets every caller turn thinking on or off with the standard `reasoning_effort`, and gives each client its own key. It is [[LiteLLM]] configured from one catalog, with a hook that speaks each provider's thinking dialect.

## In one picture
![[Agent LLM.canvas]]

![[Agent LLM - Gateway, keys and thinking.excalidraw]]

## Why it exists
- **The agents only use models.** [[Agent runtime]] keeps no model list: it names a model and a thinking level, and the gateway does the rest. A new model is one line in the catalog, and every agent and the chat's Model menu have it.
- **Thinking is a request, not a setting.** Each provider turns thinking on and off its own way. The gateway takes one standard field and translates it per provider, also when a call falls back to another provider.
- **One place for keys, spend and failures.** Each client has its own key, so it can be turned off alone and its spend is counted apart; the admin UI shows models, keys, spend and request logs.
- **The agent toolbox's twin.** [[Agent toolbox]] is the MCP gateway (tools); Agent LLM is the LLM gateway (models). Both are their own projects with their own release.

## What it serves
| Route | Does |
|---|---|
| `GET /v1/models` | the chat models in menu order (`<provider>/<model>`), and the speech groups `whisper` and `voice`; `default` (the first model) works but is not listed |
| `POST /v1/chat/completions` | a chat turn; `reasoning_effort`: `none` (default), `low`, `medium`, `high`; any other value is `400`. The header `x-agent-llm-model` names the model that answered, streamed or not |
| `POST /v1/audio/transcriptions`, `/v1/audio/speech` | speech to text (`whisper`), text to speech (`voice`) |
| `/ui` | the admin UI: models, client keys, spend, request logs |
| `/health/liveliness`, `/health/readiness`, `/metrics/` | probes and Prometheus metrics |

In the homelab: `http://agent-llm.apps.svc/v1` inside the cluster, the admin UI at `https://llm-gateway.<tailnet>/ui/` behind the consoles' Keycloak sign-in, linked from the portal's Platform page.

## Read it in this order
1. [[Agent LLM layers]] — a catalog rendered into LiteLLM's configuration, a hook, a key job.
2. [[Agent LLM thinking on demand]] — one field, two provider dialects, fallbacks included.
3. [[Agent LLM client keys]] — one key per client, kept by a cron job.

Then [[Agent LLM decisions]] and [[Agent LLM guides]].

## Knowledge it uses
[[LiteLLM]] · [[OpenAI-compatible API]] · [[Reasoning effort]] · [[LLM fundamentals]] · [[Running LLMs locally]] · [[llama-swap]] · [[Hexagonal architecture]] · [[Architecture tests]] · [[OpenBao and External Secrets]] · [[GitOps and Argo CD]]

## Where it stands (2026-12-26)
- **Deployed:** 1.1.0 on LiteLLM 1.115.0, the version in homelab-infra's `gitops/releases/agent-llm.yaml`; Open WebUI and every agent call it, and the homelab's old gateway chart is gone (homelab-infra 2.13.0). 1.1.0 names the model that answered in `x-agent-llm-model`, which the agents report and the chat shows as **Answered by** ([[2026-12-26 Chat controls, answered by and the full Map]]).
- 15 chat models (NVIDIA, Groq, Google, one local), the fallback chain Lightning → Gemini 3.5 Flash Lite → gpt-oss-120b → the local model, and the speech groups `whisper` and `voice`.
- Thinking checked on every provider: off and on, each model answering itself ([[2026-12-25 agent-llm, the LLM gateway]]).
- Client keys `agents` and `open-webui`, generated in OpenBao and registered by the `clients` cron job.
- Its repository's release workflow still needs the GitHub App's variable and secret to ask for its own deployment; 1.0.1 was deployed with `make deploy`.
