---
type: decisions
project: "[[Agent LLM]]"
tags: [agent-llm, decisions]
updated: 2026-12-26
---

# Agent LLM decisions

Newest first.


## 2026-12-26 — The model that answered goes in a header
- **Context:** a fallback answers for another model without a word, and the clients want to show who answered.
- **Decision:** `AnsweredByHook` adds `x-agent-llm-model`, the catalog name of the deployment that answered, to every chat answer, streamed or not, from the deployment LiteLLM picked (`data["deployment"]`).
- **Why:** the proxy rewrites the `model` of streamed chunks to the name asked for, so the body can't carry it; a header reaches the client before the first chunk and changes no body.
- **Consequences:** clients read one header; `x-litellm-model-api-base` still names the provider's host.

## 2026-12-25 — A component and an app never share a name
- **Decision:** the keys component is `agent-llm-keys`, apart from the app `agent-llm`; homelab-infra's root chart fails when a component and an app share a name.
- **Why:** Argo CD names each Application after its key in `gitops/values.yaml`. Both rendered one Application `agent-llm`, so deploying the app would have replaced the keys. The clash showed only at deploy time, as a sync that never ended.
- **Consequences:** the PushSecrets kept their values in OpenBao (`IfNotExists`, `deletionPolicy: None`), so the rename changed no key ([[Homelab decisions]]).

## 2026-12-25 — Three homelab releases for the cut-over
- **Decision:** 2.11 runs agent-llm next to the old gateway; 2.12 moves Open WebUI and gives every agent its key, which the old gateway also accepts as its master key, so agents on the old version keep working; agent-runtime 4.1.0 then points at agent-llm; 2.13 removes the old gateway.
- **Why:** no step leaves a client without a working gateway, and each step is checked before the next.

## 2026-12-24 — Its own project, on LiteLLM's image
- **Decision:** the gateway leaves homelab-infra's `llm-gateway` chart for its own repository, `agent-llm`: a Python package (hexagonal, import-linter contracts, tests) on LiteLLM's official image, released and deployed like every app.
- **Why:** the gateway grew behavior (thinking per provider, client keys) that a Helm values file can't hold or test. Like [[Agent toolbox]] for tools, a project of its own is versioned, tested and readable on its own.
- **Alternatives:** keep LiteLLM's YAML in the chart and template more of it (untestable logic in templates); build an image from PyPI (no admin UI, more to maintain).
- **Consequences:** the package targets Python 3.13, the image's, and uses what LiteLLM already brings (pydantic, httpx, PyYAML) instead of pycraftcore, which needs 3.14. The image's OS packages are upgraded at build, as LiteLLM's image pins versions that had known flaws.

## 2026-12-24 — Thinking on demand, translated per provider attempt
- **Decision:** callers send the standard `reasoning_effort`; the hook `ThinkingHook` checks it before routing and shapes each provider attempt after the router has chosen it: `enable_thinking` in the chat template for NVIDIA and the local models, `reasoning_effort` for Groq and Google, with a `when_off` level for models that cannot stop thinking.
- **Why:** the user chooses thinking per message. Forcing it off in the gateway broke Groq (it refused the NVIDIA-only field) and made every call fall back to NVIDIA silently: the user asked a Groq model and got a Nemotron answer.
- **Alternatives:** one field for every provider (refused by some); thinking off everywhere (no choice).
- **Consequences:** a fallback gets the dialect of its own provider; which provider answered is in `x-litellm-model-api-base` ([[Agent LLM thinking on demand]]).

## 2026-12-24 — One key per client, generated, kept by a cron job
- **Decision:** each client (`agents`, `open-webui`) has a LiteLLM virtual key generated in OpenBao with an `sk-` prefix and registered by the `clients` cron job every 5 minutes; the master key stays in the gateway.
- **Why:** a client can be cut off alone, spend is counted per client, and rotating is changing a secret.
- **Alternatives:** a sidecar (the app chart gives sidecars no secrets); the master key everywhere (no separation).

## 2026-12-24 — The admin UI with its own database
- **Decision:** agent-llm has a PostgreSQL database for keys, spend and request logs; no prompt or answer is stored, logs last 30 days; the schema is migrated by a job before each sync.
- **Why:** the admin UI and client keys need it; prompts are private.

## 2026-12-24 — The gateway owns the models
- **Decision:** the model list, names (`<provider>/<model>`), default and fallbacks live in the gateway's catalog only. [[Agent runtime]] 4.0.0 dropped its model catalog, its `/v1/models` and per-step models, and keeps one connection to the gateway.
- **Why:** two lists drifted; the user wanted one source of truth and a runtime that only uses models.
