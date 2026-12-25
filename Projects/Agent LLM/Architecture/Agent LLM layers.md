---
type: architecture
project: "[[Agent LLM]]"
order: 1
tags: [agent-llm, architecture]
updated: 2026-12-25
---

# Agent LLM layers

> The package does three jobs around LiteLLM: render its configuration from a catalog, shape each provider call for thinking, and keep the client keys. Each is one use case behind a port; LiteLLM is only an adapter.

Next: [[Agent LLM thinking on demand]]

## The three entry points
```text
  bootstrap/application/                 agent_llm/
  gateway_application ── render ──────►  RenderGatewayConfig ──► CatalogSource (YamlCatalogSource) ──► Catalog
     then exec LiteLLM                                       └──► GatewayConfigSink (LiteLlmConfigFile)
  litellm_hooks.thinking ─────────────►  ThinkingHook (CustomLogger) ──► ShapeRequest ──► Model.thinking.shape(level)
  clients_application ────────────────►  ReconcileClients ──► ClientKeys (LiteLlmClientKeys, the admin API)
```

| Entry point | Runs as | Does |
|---|---|---|
| `gateway_application` | the container's command | reads `config/catalog.yml`, writes LiteLLM's YAML to `/tmp`, then replaces itself with the LiteLLM proxy |
| `litellm_hooks.thinking` | loaded by LiteLLM from the rendered file | the `ThinkingHook` instance, built from the same catalog |
| `clients_application` | the `clients` cron job | registers each client's key ([[Agent LLM client keys]]) |

## The domain
Plain Python, no framework: `Catalog` (providers, models, fallbacks, speech groups, routing), `Provider`, `Model` (`<provider>/<model>`, its thinking style), `SpeechGroup`, `RoutingPolicy` (cooldown, allowed failures), `Client` (alias, key variable), `ThinkingLevel` (`none`, `low`, `medium`, `high`) and the styles `TemplateSwitch` and `ReasoningEffort`, each returning a `RequestShape`. A catalog that names an unknown provider, repeats a model or lets a model fall back to itself raises `InvalidCatalog` at start.

## The rendered configuration
Each chat model becomes a LiteLLM model group whose deployments are the model itself, then each fallback, with `order` 1, 2, 3…: LiteLLM's router tries them in that order and leaves a failing deployment aside for the cooldown. Retries are off, because the order is the retry.

## Boundaries
The import-linter contracts in `.importlinter`: adapter → application → domain; no LiteLLM, FastAPI, httpx, pydantic or YAML in the domain or the use cases; outbound adapters never import inbound ones; only the inbound hook imports LiteLLM; `agent_llm` never imports `bootstrap` ([[Architecture tests]], [[Hexagonal architecture]]).

## Check yourself
1. Why does the package render a file and then become LiteLLM, instead of running LiteLLM as a library?
> [!success]- Answer
> The proxy, its admin UI, its database migrations and its hooks are all built for LiteLLM's own start-up. Rendering the file keeps the catalog, its checks and its tests in our code, and leaves LiteLLM to do what it is built for. The same image runs both.
2. Why are retries off when calls must survive a failing provider?
> [!success]- Answer
> Each model group already lists the fallbacks as ordered deployments. A retry would call the failing provider again; the next deployment is a different provider. The cooldown keeps a failed one aside for 60 seconds.

## Go further
- [LiteLLM proxy configuration](https://docs.litellm.ai/docs/proxy/configs)
