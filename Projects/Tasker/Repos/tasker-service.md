---
type: repository
project: "[[Tasker]]"
repo: tasker-service
language: Python
status: active
tags: [repository, tasker, python]
updated: 2026-12-11
---

# tasker-service

> Tasker's one service: workflows and favourite cards with their owner, schedules, runs and their steps, and the run workers that walk the cards. FastAPI, hexagonal, same shape as [[Kitchen Atelier]] and [[Notification service]].

## Layout
| Path | What it holds |
|---|---|
| `src/tasker_service/domain/model/` | `card/` (`Card` and one module per kind, `CardSpec`, `CardGraph`, `Connection`, `CardPath`), `workflow/` (`Workflow`, `WorkflowSchedule`), `run/` (`Run` and its transitions, `RunStep`, `RunTrigger`), `favorite/`, `owner/`, `access/` (`Requester`) |
| `src/tasker_service/domain/service/` | `CardCatalog` (every spec; builds a card from JSON), `WorkflowRules`, `RunPlanner` (the next wave), `AccessPolicy` |
| `src/tasker_service/application/` | one inbound port per use case, outbound ports (`WorkflowRepository`, `RunRepository`, `ScheduleBook`, `HttpCaller`, `CodeSandbox`, `AgentGateway`, `NotificationOutbox`, `Clock`…), helpers (`WorkflowAccess`, `CardGraphRunner`, `CardActionPerformer`, `RunCanceller`), use cases |
| `src/tasker_service/adapter/inbound/worker/` | `RunWorker`: claims a queued run and executes it |
| `src/tasker_service/adapter/outbound/` | PostgreSQL repositories and the schedule book, the outbox writer, the httpx caller, the sandbox client, the A2A gateway, the clock |
| `src/bootstrap/` | configuration, DI (`TaskerDI` with `CARD_KINDS`, storage, messaging), `TaskerContainer` (use cases, `boot()`), the FastAPI app and its routers |
| `devops/docker/`, `devops/helm/values.yml` | the image (service and sandbox), and its chart values (port 8003, env, NetworkPolicy) |
| `.importlinter` | the import rules between layers, checked by `make imports` |

## How it runs
`make run` serves the API on `:8003`; `boot()` starts the outbox relay, the schedule ticker, `RUN_WORKERS` run workers, the lease reaper and two retention jobs beside it. `make sandbox` serves the code sandbox on `127.0.0.1:8090` ([[Tasker run lifecycle]]). Config follows [[pycraftcore]]'s `root.yml` + `connector`/`operation` pattern.

## How it's released
Tag on `main` → image (amd64 + arm64) + kube-charts `app` chart → `apps.taskerService` in homelab-infra's `versions.yaml` → `make apply R=tasker-service` ([[Homelab - Release an app]]). Until pycraftcore 8.0.0 is on PyPI, `[tool.uv.sources]` points at a local checkout.

## Knowledge it uses
[[Hexagonal architecture]] · [[Dependency injection]] · [[Transactional outbox]] · [[Event-carried state transfer]] · [[Kafka]] · [[Forward authentication]] · [[ASGI]] · [[pycraftcore]]
