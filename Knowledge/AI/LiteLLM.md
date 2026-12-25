---
type: concept
domain: AI
level: intermediate
tags: [concept, ai, llm]
updated: 2026-12-25
---

# LiteLLM

> An open-source LLM gateway: one OpenAI-compatible API in front of a hundred providers, with routing, fallbacks, virtual keys, spend tracking and an admin UI.

## Why it matters
Every provider has its own API, limits and failures. A gateway gives callers one address and one key, and keeps the provider choice, the failover and the accounting in one place. Callers then speak only the [[OpenAI-compatible API]].

## How it works
- **Model groups.** A model name maps to one or more deployments (a provider and its model). The router picks one by a strategy; with `order`, it tries them in sequence.
- **Fallbacks and cooldown.** A deployment that fails is left aside for a cooldown, and the call goes to the next deployment or fallback group.
- **Hooks.** A `CustomLogger` subclass can change a request before routing (`async_pre_call_hook`) and per provider attempt (`async_pre_call_deployment_hook`).
- **Virtual keys.** With a PostgreSQL database, the proxy issues keys (`/key/generate`) with aliases, budgets and metadata, and logs spend per key.
- **Configuration.** One YAML file: `model_list`, `router_settings`, `litellm_settings`, `general_settings`; values can read the environment with `os.environ/NAME`.

## In our projects
[[Agent LLM]] renders LiteLLM's file from its own catalog, adds a hook for thinking ([[Agent LLM thinking on demand]]) and keeps one virtual key per client ([[Agent LLM client keys]]).

## Pitfalls
- Keys must start with `sk-`.
- The PyPI package has no admin UI; the official image does.
- Its image pins OS packages; rebuild it to take security fixes.

## Check yourself
1. Why are provider fallbacks better in the gateway than in each caller?
> [!success]- Answer
> One policy for every caller, one cooldown shared by all of them (a provider failing for one is skipped for all), and callers that don't need to know providers exist.

## Go further
- [LiteLLM documentation](https://docs.litellm.ai/)
