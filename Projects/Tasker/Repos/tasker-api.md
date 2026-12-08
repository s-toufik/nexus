---
type: repository
project: "[[Tasker]]"
repo: tasker-api
language: Python
status: active
tags: [repository, tasker, python]
updated: 2026-12-08
---

# tasker-api

> Tasker's API: workflows, favourites, tasks and triggered tasks with their owner, runs and their block results. Starts runs over Kafka through an outbox, follows them from `task-runs`, schedules triggered tasks. FastAPI, hexagonal, same shape as [[Kitchen Atelier]] and [[Agent runtime]].

## Layout
| Path | What it holds |
|---|---|
| `src/tasker_api/domain/` | `access/` (`Requester`, `AccessPolicy`), `card/` (`NotificationCard`, `sealed_graph`), `workflow/`, `task/` (`Task`, `TriggeredTask`, `Schedule`), `run/` (`TaskRun` and its transitions, `RunRequest`, `RunProgress`), `owner/` |
| `src/tasker_api/application/` | inbound ports (one per use case), outbound ports (repositories, `RunQueue`, `RunControls`, `ScheduleCalendar`, `Clock`), use cases |
| `src/tasker_api/adapter/inbound/` | `kafka/` (`RunProgressListener`), `schedule/` (`ScheduleTicker`) |
| `src/tasker_api/adapter/outbound/` | PostgreSQL repositories, `PostgresRunQueue` / `PostgresRunControls` with the outbox, `cronsim` calendar, event mapper, retention jobs |
| `src/bootstrap/` | configuration, DI (`TaskerDI`, `StorageDI`, `MessagingDI`), `TaskerContainer`, the FastAPI app and its routers |
| `devops/docker/`, `devops/helm/values.yml` | the image, and its chart values (port 8003, env, NetworkPolicy) |
| `tests/architecture/` | the import rules between layers |

## How it runs
`make run` serves the API on `:8003` with five background tasks beside it: the outbox relay, the progress listener, the schedule ticker, task retention and outbox retention ([[Tasker run lifecycle]]). Config follows [[pycraftcore]]'s `root.yml` + `connector`/`operation` pattern.

## How it's released
Tag on `main` → image (amd64 + arm64) + kube-charts `app` chart → `apps.taskerApi` in homelab-infra's `versions.yaml` → `make apply R=tasker-api` ([[Homelab - Release an app]]). Until pycraftcore 7.2.0 is on PyPI, `[tool.uv.sources]` points at a local checkout.

## Knowledge it uses
[[Hexagonal architecture]] · [[Dependency injection]] · [[Transactional outbox]] · [[Event-carried state transfer]] · [[Kafka]] · [[Forward authentication]] · [[ASGI]] · [[pycraftcore]]
