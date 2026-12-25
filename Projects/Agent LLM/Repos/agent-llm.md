---
type: repository
project: "[[Agent LLM]]"
repo: https://github.com/s-toufik/agent-llm
language: Python 3.13 (tested on 3.14)
status: active
tags: [repository, agent-llm]
updated: 2026-12-25
---

# agent-llm

> The LLM gateway: a catalog, a thinking hook and a key job around LiteLLM's proxy.

## Layout
| Path | What it holds |
|---|---|
| `src/agent_llm/domain/` | `Catalog`, `Provider`, `Model`, `SpeechGroup`, `RoutingPolicy`, `Client`, `ThinkingLevel`, `TemplateSwitch`, `ReasoningEffort`, `RequestShape`; `InvalidCatalog`, `UnknownThinking` |
| `src/agent_llm/application/` | `RenderGatewayConfig`, `ShapeRequest`, `ReconcileClients`; ports `CatalogSource`, `GatewayConfigSink`, `ClientKeys` |
| `src/agent_llm/adapter/inbound/litellm/` | `ThinkingHook` |
| `src/agent_llm/adapter/outbound/` | `catalog/` (schema, mapper, `YamlCatalogSource`), `litellm/` (`LiteLlmConfigFile`, `LiteLlmClientKeys`) |
| `src/bootstrap/` | settings, `GatewayConfiguration`, `GatewayContainer`, the three entry points |
| `config/` | `catalog.yml`, `debug.yml`, `deploy.yml` |
| `devops/` | the Dockerfile on LiteLLM's image, `helm/values.yml` for the app chart (secrets, migrations, the `clients` cron job) |
| `tests/` | mirrors `src/`; a real LiteLLM router against a fake provider; the release files kept in step |

## Make targets
`venv install install_dev update_dependency test lint imports fix format typecheck check render run clients clean docker_build`

## Knowledge it uses
[[LiteLLM]] · [[Reasoning effort]] · [[Hexagonal architecture]] · [[Architecture tests]]
