---
type: repository
project: "[[Tasker]]"
repo: tasker-executor
language: Python
status: active
tags: [repository, tasker, python]
updated: 2026-12-08
---

# tasker-executor

> Runs Tasker graphs read from Kafka and reports each block back; publishes cards to their topics. Knows nothing about users. Hexagonal, health endpoints only over HTTP.

## Layout
| Path | What it holds |
|---|---|
| `src/tasker_executor/domain/` | `graph/` (`Graph`, `Block`, `BlockKind`), `block/` (one spec per kind, placeholders), `card/` (`CardRoutes`, `Card`, `card_id`), `run/` (`RunOrder`, `RunCancellation`, outcomes) |
| `src/tasker_executor/application/` | `GraphWalker`, `BlockExecutor` and one runner per kind, `CardBlockRunner`, `RunCancellations`, use cases `ExecuteRun` and `CancelRun` |
| `src/tasker_executor/adapter/inbound/kafka/` | `RestartingConsumer`, a listener and a reader per topic |
| `src/tasker_executor/adapter/outbound/` | Kafka reporter and card publisher, httpx client, pycraftcore sandbox, A2A agents, clock |
| `src/bootstrap/` | configuration (limits, agents, card routes), DI, `ExecutorContainer`, the health-only ASGI app |
| `devops/docker/`, `devops/helm/values.yml` | the image, and its chart values (port 8005, env, the NetworkPolicy fence) |

## How it runs
`make run` serves health on `:8005`; two background listeners do the work: run orders from `tasks`, cancellations from `task-controls` (a consumer group per replica) ([[Tasker run lifecycle]]).

## How it's released
Tag on `main` → image + chart → `apps.taskerExecutor` in `versions.yaml` → `make apply R=tasker-executor`.

## Knowledge it uses
[[Hexagonal architecture]] · [[Kafka]] · [[Event-carried state transfer]] · [[Idempotent consumer]] · [[Agent2Agent protocol]] · [[AI agents and sandboxing]] · [[asyncio]] · [[pycraftcore]]
