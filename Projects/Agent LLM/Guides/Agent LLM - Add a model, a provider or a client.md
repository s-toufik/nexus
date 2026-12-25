---
type: guide
project: "[[Agent LLM]]"
tags: [guide, agent-llm]
updated: 2026-12-25
---

# Agent LLM - Add a model, a provider or a client

> Change the catalog; every agent and the chat's Model menu follow.

**Where:** `agent-llm`, then homelab-infra for secrets · **All guides:** [[Agent LLM guides]]

## A model
1. Add a line under `models` in `config/catalog.yml`: its provider, its id, and its `thinking` if it differs from its provider's.
2. To make it a fallback, add it to `fallbacks`.
3. Check:

   ```bash
   make check
   ```

   ```bash
   uv run ruff check . && uv run lint-imports .importlinter && uv run ty check && uv run pytest --disable-warnings
   ```

4. Release ([[Agent LLM - Release a version]]). Open WebUI's Model menu lists it at its next sync, within 30 minutes.

## A provider
1. Add an entry under `providers`: LiteLLM's route, `key_env`, `api_base` if any, its timeout and its thinking style (`switch` or `effort`).
2. Add its key variable to `.env.example` and `secretEnv` in `devops/helm/values.yml`.
3. In homelab-infra, add the variable to `providers.env` in `gitops/local/agent-llm-keys/values.yaml`, then store the key:

   ```bash
   make secret-set SECRET=llm-gateway KEYS="<PROVIDER>_API_KEY"
   ```

## A client
1. Add an alias and a variable under `clients.keys` in `config/<APP_ENV>.yml`, and the variable to `.env.example` and `devops/helm/values.yml`.
2. In homelab-infra, add a `generated` entry with `prefix: sk-` to `gitops/local/agent-llm-keys/values.yaml`, and give the client the same OpenBao key.

---

## Why it works
- [[Agent LLM layers]] · [[Agent LLM client keys]]
