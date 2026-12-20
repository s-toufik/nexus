---
type: project
status: active
started: 2025
repos: [pycraftcore]
tags: [project, pycraftcore, python, library]
updated: 2026-12-20
---

# pycraftcore

> A shared technical foundation for Python services: configuration, logging, telemetry, resilient HTTP, HTTP APIs on Litestar, FastAPI or BlackSheep, database repositories, safe SQL and a sandbox for untrusted Python. Small swappable building blocks — each a port plus adapters — not a framework.

## In one picture
![[pycraftcore.canvas]]

## Why it exists
Every service needs the same plumbing: read config, log with a request id, trace, call APIs that fail, serve HTTP, talk to a database. Written once, tested once, used by [[Agent runtime]], [[Agent toolbox]] and [[Web framework benchmark]] — so those services contain only their own logic.

## What's inside
| Area | Modules |
|---|---|
| Set up | `application_configuration`, `logger`, `telemetry`, `context`, `authentication`, `jwt`, `oidc` (access tokens: `JwksTokenVerifier`, `ClientCredentialsTokenProvider`, `AccessTokenAuth`) |
| Talk out | `http`, `resilient_http` (with `retry`, `circuit_breaker`) |
| Serve | `web` + `web_litestar`, `web_fastapi`, `web_blacksheep`, `web_starlette` |
| Tools | `mcp` (framework-free ports), `mcp_sdk` (the same ports on the official MCP SDK) |
| Store | `repository` (SQLite, PostgreSQL, MongoDB, SQLAlchemy), `migration` (`pycraftcore-migrate`: SQL migrations under an advisory lock) |
| Work and messages | `messaging` (Kafka), `outbox`, `work_queue`, `scheduling`, `dag`, `templating`, `a2a`, `chat` (Slack), `mail` (SMTP) |
| Run safely | `query_language` (read-only SQL), `runtime` (Python sandbox) |
| Utilities | `file_handler`, `serializer`, `computation_engine`, `profiler` |

## Read it in this order
1. [[pycraftcore modules]] — the port/adapter shape, extras, design rules.
2. [[pycraftcore configuration]] — connectors, operations, servers.
3. [[pycraftcore web toolkits]] — one API contract over three frameworks.
4. [[pycraftcore resilience]] — retries, circuit breaker, timeouts.
5. [[pycraftcore runtime sandbox]] — how untrusted code runs and calls back.

Then [[pycraftcore decisions]] and [[pycraftcore guides]].

## Knowledge it uses
[[Hexagonal architecture]] · [[Dependency injection]] · [[Repository pattern]] · [[Retry and backoff]] · [[Circuit breaker]] · [[ASGI]] · [[Python web frameworks]] · [[Server-sent events]] · [[Data validation with pydantic and msgspec]] · [[asyncio]] · [[OpenTelemetry]] · [[Python packaging]] · [[uv and pyproject]] · [[AI agents and sandboxing]]

## Where it stands (2026-12-20)
- **9.1.1, on PyPI:** an MCP tool whose parameter names aren't Python identifiers (`for`, `from`, `filter-query`) is served with safe names (`for_`, `filter_query`) mapped back on the call; it used to raise `ValueError` while building the tool's signature ([[2026-12-20 Toolbox crash on Grafana tool parameters]]). The README now covers `oidc`, `migration`, `RootPathMiddleware` and the snapshot releases, and names no other project.
- **9.1.0**, used by every Python app of the homelab. 9.0.0 brought `oidc` (verify a Keycloak access token against the realm's keys, get one with client credentials, add it to outgoing calls: [[Access tokens and resource servers]]) and `migration` (`pycraftcore-migrate <dir>` applies the `-- migrate:up` part of each SQL file once, in order, recorded in `schema_migrations`: [[Database migrations]]); the gateway identity middleware is gone, replaced by `BearerTokenMiddleware`. 9.1.0 adds `RootPathMiddleware`, for an app served under a path prefix such as `/api/kitchen`.
- **8.0.0** (7.2.0 and 7.3.0 were never published; their work ships in 8.0.0): `messaging` (a CloudEvents `Event`, Kafka publisher and consumer with retries, a dead-letter topic and trace context), `outbox` (the [[Transactional outbox]] and its `OutboxRelay`), `a2a` (`A2aClient`, `SdkA2aClient`), the gateway identity middleware (`X-Gateway-Secret` + `Remote-*` → `GatewayIdentity`), `chat` (Slack) and `mail` (SMTP) clients, `work_queue` (a PostgreSQL queue with `SKIP LOCKED` claims and leases), `scheduling` (cron and `PeriodicJob`), `dag`, `templating`, and a remote code sandbox. **Breaking:** every connector, operation and server refuses unknown keys, and the configuration models are plain dataclasses with no pydantic ([[pycraftcore decisions]]). Used by [[Tasker]], [[Notification service]] and [[Agent runtime]].
- Published on PyPI by a tag on `main`, development builds on TestPyPI by a tag on `develop` ([[pycraftcore - Release a version]]); Python 3.14, `ty` strict.
- **7.1.0: MCP without a library.** `mcp` ports (`McpClient`, `ToolServer`, `RemoteTool`, `CallResult`, `ServedTool`) plus `mcp_sdk`, the same ports on the official MCP SDK (`SdkMcpClient`, `SdkToolServer`, `create_server`, `create_app`). [[Agent runtime]] and [[Agent toolbox]] both moved their MCP code onto these ports. A minimal `web_starlette` toolkit (actuator, request id) came with it, since `mcp_sdk.create_app` serves the SDK's Starlette app and needed pycraftcore's own conventions, not a framework already covered.
- **7.1.1:** implements OpenTelemetry 1.46's log-processor `shutdown(timeout_millis=…)` signature; a batch processor registered after one missing the new argument used to raise at exit and lose its buffered logs ([[pycraftcore decisions]]). Requires OpenTelemetry 1.46.
- Latest entry: see the [[Log]].
