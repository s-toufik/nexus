---
type: decisions
project: "[[pycraftcore]]"
tags: [pycraftcore, decisions]
updated: 2026-12-20
---

# pycraftcore decisions

## 2026-12-20 — An MCP tool keeps its remote parameter names
- **Context:** the SDK tool server builds a Python signature from each remote tool's parameters, so a remote server's tools can be republished. Grafana's MCP server names parameters `for`, `from` and `filter-query`; `inspect.Parameter` refuses them, and the toolbox crashed at boot.
- **Decision:** a parameter whose name isn't a Python identifier, or is a keyword, gets a safe name (`for_`, `filter_query`); the handler keeps the mapping and calls the remote tool with the original names.
- **Why:** the remote server's contract stays exactly as it is, and the agent sees a valid schema. The fix lives where signatures are built, once for every consumer.
- **Alternatives:** dropping tools with such parameters (the toolbox would silently lose Grafana's alerting and Tempo tools); a toolbox-side rename list (every consumer would need its own).
- **Consequences:** 9.1.1, a patch: the names an agent sees change only for parameters that could not be served before.

## 2026-12-11 — Configuration models are plain; the boundary is strict
- **Context:** some configuration models carried pydantic in them (`__pydantic_config__` to refuse unknown keys, a pydantic discriminator on MCP tools), and only those refused a misspelled key; the others ignored it silently.
- **Decision:** every model in `application_configuration/model` is a plain dataclass that checks its own rules in `__post_init__`; pydantic stays in the adapter's schema, which parses the YAML into the models and refuses unknown keys everywhere (`extra="forbid"` there, inherited by every nested model). A test keeps pydantic out of the models.
- **Why:** the models are the library's domain: they shouldn't depend on a parsing framework, and one rule at the boundary is simpler than a flag per class.
- **Alternatives:** keep the flag on a few models (inconsistent: a typo in an API connector went unnoticed); write a parser without pydantic (a lot of code for what the adapter already does well).
- **Consequences:** 8.0.0, a major version: a config with a stray key now fails at load, with its path. An MCP tool error now says `McpTool` where it said `wrapper`.

## 2026-11-25 — MCP gets ports too, framework-free first
- **Context:** [[Agent runtime]] and [[Agent toolbox]] both talked to the official MCP SDK directly, each with its own retry and session handling.
- **Decision:** `mcp` declares `McpClient` and `ToolServer` with no library import; `mcp_sdk` implements them on the official SDK (`SdkMcpClient`, `SdkToolServer`), the same shape as every other module here (port first, one adapter per technology).
- **Why:** the two services had already drifted on retry counts and error handling for the same problem; one adapter, tested once, replaces both.
- **Consequences:** a minimal `web_starlette` toolkit was added alongside it, only `create_app` and `actuator_router`, since `mcp_sdk.create_app` serves the SDK's own Starlette app and needed pycraftcore's conventions, not a second full web-framework contract ([[pycraftcore web toolkits]]).

## 2026-12-05 — The telemetry extra requires OpenTelemetry 1.46
- **Context:** OpenTelemetry 1.46 made logs stable (`opentelemetry.sdk.logs`) and calls each log processor's `shutdown(timeout_millis=…)`. `RequestIdLogRecordProcessor.shutdown()` took no argument, so a service's shutdown raised `TypeError`: jobs exited with an error and were retried, and the batch processor after it never flushed the last logs.
- **Decision:** 7.1.1 implements the 1.46 interface (`shutdown(timeout_millis, **kwargs)`, `force_flush(timeout_millis)`), imports from the stable module, and the extra requires `opentelemetry-*>=1.46`. A test shuts the provider down through the SDK and checks the buffered record reaches the exporter.
- **Why:** supporting both interfaces would mean version checks in the adapter; services lock their dependencies, so one minimum version is enough.
- **Consequences:** a service on pycraftcore 7.1.1 runs OpenTelemetry 1.46 or later.

## Building blocks, not a framework
- **Decision:** independent modules, each a port + adapters; services compose what they need.
- **Why:** no inversion of control imposed on services; any module can be replaced or skipped.
- **Alternatives:** a framework owning the app lifecycle (tighter, harder to leave).

## One extra per module
- **Decision:** third-party packages behind extras; CI installs each extra alone.
- **Why:** small images and dependency trees; import errors surface in CI, not in production.

## Three web frameworks behind one toolkit contract
- **Decision:** `web_litestar`, `web_fastapi`, `web_blacksheep` with the same four functions, shared tests.
- **Why:** services pick the framework that fits (FastAPI for agent-runtime, all three in the benchmark) while keeping identical conventions; makes [[Web framework benchmark]] fair.
- **Consequences:** every web feature is built three times — the shared tests keep them equal.

## SQLAlchemy as a fourth repository adapter
- **Decision:** `repository/adapter/sql/sqlalchemy/`: a factory and a repository like the other adapters, plus engine builders. The factory only manages the engine (build once, `ping()`, dispose); how it's built is injected, `PostgresEngineBuilder(PostgresConnector)` or `SqliteEngineBuilder(SqliteConnector)`, so the factory never knows the database and reuses the existing settings and mappers. Both run on the psycopg and aiosqlite drivers already in the `repository` extra; `sqlalchemy` joins that extra.
- **Why:** some libraries only take a SQLAlchemy engine (the A2A SDK's `DatabaseTaskStore` in agent-runtime). Building it from the same connector keeps one way to configure databases, and `connection()` is already how services hand a database to a library (`MongoClient` and aiosqlite to LangGraph).
- **Alternatives:** a SQLAlchemy engine built inside each service (configuration and pool rules repeated per service); replacing the psycopg and aiosqlite adapters with SQLAlchemy (heavier for services that only run SQL); a separate extra (every other adapter ships in `repository`); one factory branching on a dialect, with its own settings and mapper (it had to know every database, and repeated the PostgreSQL and SQLite settings).
- **Who prepares SQLite:** `SqliteDatabaseFile` (in the `sqlite` package) is the one place that knows where a SQLite file lives and creates its folder; both SQLite factories use it, so the SQLite engine builder uses it too. The per-connection PRAGMAs (busy timeout, `synchronous`) stay with whoever opens the connections, because SQLite forgets them when a connection closes; only WAL is saved in the file.
- **Consequences:** no ORM or models in pycraftcore; tables belong to the code that owns them.

## MongoDB TTL indexes kept in pycraftcore
- **Decision:** `MongoTtlIndex(field, expire_after_seconds).ensure(collection)` in the MongoDB adapter creates a missing TTL index, changes another expiry in place with `collMod`, and otherwise does nothing; it returns what it did (`TtlIndexChange`).
- **Why:** MongoDB refuses to create a TTL index again with another expiry. A library that creates its own (LangGraph's `MongoDBSaver`) then stops the service at boot after a retention change: agent-runtime went into a crash loop when its conversation TTL went from an hour to a week. Index management is about the database, not the service, so it belongs with the other MongoDB code and any service can use it.
- **Alternatives:** a fix inside agent-runtime (MongoDB code in a service); dropping and recreating the index (rebuilds it, and needs no less privilege); dropping the database by hand after each TTL change.
- **Consequences:** changing an index needs the `collMod` action (`dbAdmin` or root), more than `readWrite`.

## A generic YAML tree reader
- **Decision:** `OmegaTreeReader(root_file, folders)` reads any tree of YAML: folders merged in name order, the root file last, `${…}` resolved, `read(key)` returning plain data for the caller's own pydantic model. `OmegaConfigurationReader` is now that reader plus the configuration's layout and schema.
- **Why:** agent-runtime's agent folders wanted the same loading as `config/` without copying the merge and the error handling.
- **Consequences:** errors name the file or the key: a missing root file, key, mapping or environment variable fails at once.

## Databases and A2A split into connectors and operations
- **Decision:** a database connector holds only what every use needs to connect (engine, host, port, auth, `timeout`, a typed `pool` of `min`/`max`); a `DatabaseOperation` holds what one use does (`database`, `collections` by role, `ttl`, `parameters`) and is what the settings mappers take. An `A2aConnector` (`base_url`, `timeout`, `binding`) and `A2aOperation` join API, file and MCP. 6.0.0.
- **Why:** `default_name`, `pool.timeout_ms` and `pool.ttl` were one use's settings inside the connection, and collection names lived in code; two uses of one server needed two connectors. A2A settings sat in a server's free-form `parameters`.
- **Alternatives:** keep `default_name` on the connector as a default (PostgreSQL connects to one database, but every use would still repeat names and TTLs elsewhere); the connect timeout in the operation (it's the same for every use, so it belongs with the connection).
- **Consequences:** unknown keys are refused on database connectors, pools and operations, so a 5.x config fails at load with the key to move instead of being half-ignored. MongoDB's pool stays pymongo's: mapping `pool.max` (default 1) would shrink it. The PostgreSQL connect timeout also stops a ping to an unreachable host from hanging.

## Configuration as connectors, operations and servers
- **Decision:** YAML + OmegaConf, env interpolation, pydantic validation; only the loader reads the environment.
- **Why:** one vocabulary for every service; fail at boot, not mid-request.

## A process-level Python sandbox with a host bridge
- **Decision:** subprocess + rlimits + import/open guards + loopback token bridge.
- **Why:** cheap enough to run per tool call, good enough inside a fenced pod.
- **Alternatives:** container per run (stronger, slower, needs a runtime); in-process `exec` (no isolation).
