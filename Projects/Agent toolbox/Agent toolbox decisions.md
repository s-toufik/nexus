---
type: decisions
project: "[[Agent toolbox]]"
tags: [agent-toolbox, decisions]
updated: 2026-12-18
---

# Agent toolbox decisions

Newest first.

## 2026-12-17 — Keycloak tokens replace the toolbox's own
- **Decision:** 2.0.0 checks Keycloak access tokens (pycraftcore's `BearerTokenMiddleware` with a `JwksTokenVerifier`: issuer, audience `homelab-api`, role `tool:use`) on `/mcp` and every `/mcp/<scope>`. `POST /auth/token` is gone, and so are `users_tables` and the MongoDB server. `TOOLBOX_ALLOWED_HOSTS` replaces `TOOLBOX_EXTRA_ALLOWED_HOSTS`.
- **Why:** the rebuilt homelab signs every call with one realm: each agent gets its token with its own client credentials, and the role says which callers may use tools. A token the toolbox issued itself said nothing about who asked.
- **Consequences:** a client needs a realm token ([[Agent toolbox - Connect a client]]); the kitchen scope's aliases moved to `postgres_*` on the kitchen database.

## 2026-11-25 — `python_executor` describes rules and names, not stubs
- **Decision:** the description is built by `PythonToolDescription`: a lead sentence (one sentence, under 160 characters: what catalogues show), five rules, the allowed modules and the names of the tools callable in code. The rules: call a tool as a function with keyword arguments (it returns what a direct call returns, `ToolError` on failure); use it for heavy work and return a summary or a path; look at a tool's data shape first with one direct call with a small limit, or a short script; pass JSON values; assign `result`. The tool lines appear only when tools are callable. `python_stub`, `call_signature` and `summary` left `tool_text.py`.
- **Why:** the description held one Python stub per tool of the scope (signature, full return shape, first sentence). It grew with every republished tool, without limit for MongoDB and PostgreSQL, and was sent with every plan step that used the tool. Each tool's parameters are already in its own schema.
- **Alternatives:** signatures without return shapes (still grows with the scope); a shape cut to a fixed length (still wrong for nested data). Asking the model to look at the real data once beats both.
- **Consequences:** about 1.5k characters for any scope. The agent's generic prompts no longer explain the tool: its description is the only place ([[Agent runtime decisions]], [[Tool descriptions]]).

## 2026-11-18 — `scope_kitchen` gains read-only Mongo/Postgres tools
- **Decision:** `scope_kitchen` (`config/debug/operation/scope.yml`), previously just `[python_executor]`, now also lists `mongodb_find`, `mongodb_aggregate`, `mongodb_collection_schema`, `mongodb_collection_indexes`, `mongodb_list_collections`, `postgres_list_schemas`, `postgres_list_objects`, `postgres_get_object_details`, `postgres_execute_sql` — a curated read-only subset, not the `mongodb_*`/`postgres_*` wildcard `scope_analysis` uses.
- **Why:** the kitchen agent now has real data to read ([[Kitchen Atelier]]'s recipes and ingredient catalog) and should see only that, not every collection and schema the shared MongoDB/PostgreSQL instances also hold.
- **Consequences:** see the full story, including the Mongo/Postgres side, in [[Kitchen Atelier decisions]].

## 2026-11-15 — Tools served by scope, one endpoint each
- **Decision:** a scope is an `mcp` operation on the `self` connector (`config/debug/operation/scope.yml`): a name and shell-style patterns of tool names. Each scope gets its own MCP server at `/mcp/<scope>` (`all` stays at `/mcp`), its own publisher filtering catalog changes by scope, and, when its patterns name it, its own `python_executor` built over the scope's view, so its description and its sandbox bridge cover only that scope's tools. `python_executor` is opt-in: a scope that runs no code (observation, security) doesn't list it.
- **Why:** each agent should discover only the tools meant for it ([[Agent runtime agents]]); an endpoint per scope enforces it on the toolbox's side: a tool outside the scope can't be listed or called there, even by a model that invents its name.
- **Alternatives:** scopes as tags in `_meta`, filtered by each client (the toolbox would still serve every tool to anyone); one toolbox per scope (eight deployments for one catalog).
- **Consequences:** a new tool must be added to the patterns of the scopes that should offer it; tools from other MCP servers join or leave the matching scopes live. One Starlette app runs every scope's session manager; only the main server boots the toolbox.

## 2026-11-08 — Republish other MCP servers, prefixed and allow-listed
- **Context:** the agent should use Grafana, MongoDB and PostgreSQL, also from Python code.
- **Decision:** `external_mcp_*` connectors; tools wrapped as `McpBackedTool`, published `<prefix>_<name>`, with an optional allowlist. Prometheus' MCP server left out: Grafana's covers PromQL.
- **Why:** one catalogue, one network exit, sandbox access for free.
- **Alternatives:** the agent connects to each server itself (no sandbox access, more network paths); write our own Grafana/Mongo/Postgres tools (duplicate work).

## Tools callable from the sandbox
- **Decision:** `SandboxToolBridge` routes sandboxed calls through the same `InvokeToolUseCase`; a contract test checks parity.
- **Why:** one validation and logging path; the model can compose tools in code.
- **Consequences:** a sandbox escape would reach only what tools reach — hence read-only accounts and the NetworkPolicy fence.

## Tools independent of MCP
- **Decision:** `Tool[Input, Output]` with pydantic models; MCP is an inbound adapter.
- **Why:** tools are testable alone; another transport would be another adapter.

## Read-only SQL checked before the database
- **Decision:** `users_tables` parses and transpiles the statement (pycraftcore `query_language`, sqlglot) and refuses anything that writes or changes the schema.
- **Why:** defence in depth with a read-only database account.

## Allowed hosts
- **Decision:** only the host in `TOOLBOX_URL` (+ `TOOLBOX_EXTRA_ALLOWED_HOSTS`) is accepted.
- **Why:** DNS-rebinding protection: a web page can't make your browser call a local MCP server.
