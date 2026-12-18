---
type: guide
project: "[[Agent toolbox]]"
tags: [guide, agent-toolbox]
updated: 2026-12-18
---

# Agent toolbox - Configure it

> The environment variables and configuration files: URL and allowed hosts, tokens, working directory, sandbox tool access, other MCP servers, telemetry.

**Where:** on your Mac (`.env`, `config/`), or the deployment's values · **All guides:** [[Agent toolbox guides]]

| Variable | Meaning |
|---|---|
| `APP_ENV` | Which `config/<APP_ENV>/` folder is read (`debug` by default) |
| `LOG_LEVEL` | `DEBUG`, `INFO`, `WARNING`, `ERROR` or `CRITICAL`, in upper case; read by `root.yml` (`log`), `INFO` when unset |
| `CONFIGURATION_DIR` | Where `config/` is (`./config` by default) |
| `DEPLOYMENT_ENVIRONMENT` | Label shown by `/actuator/info` and on telemetry |
| `TOOLBOX_URL` | The URL clients use, e.g. `http://<host>:<port>/mcp`. Sets the MCP path and the allowed host; the listening address comes from Granian (`--host`/`--port`, or `GRANIAN_HOST`/`GRANIAN_PORT` in Docker) |
| `TOOLBOX_ALLOWED_HOSTS` | Other `host:port` values clients may use, comma-separated; `host:*` allows any port. In the homelab: the portal's name and the in-cluster Service |
| `APP_ROOT_PATH` | The path the portal serves it under, `/api/toolbox`; set by the `app` chart |
| `OIDC_ISSUER`, `OIDC_JWKS_URL`, `OIDC_AUDIENCE` | Which access tokens the MCP endpoints accept: the realm's public issuer, its in-cluster signing keys, the audience `homelab-api` ([[Access tokens and resource servers]]) |
| `APP_REQUIRED_ROLE` | The role a caller needs: `tool:use` |
| `WORKING_DIRECTORY` | The folder file tools and the sandbox are confined to; unset = no working directory |
| `SANDBOX_TOOL_ACCESS` | `true` to make the tools callable from `python_executor` code |
| `GRAFANA_MCP_URL`, `POSTGRES_MCP_URL` | Other MCP servers whose tools are republished (see [[Agent toolbox - Add an MCP server]]); empty = skipped |
| `MCP_REFRESH_INTERVAL`, `MCP_RETRY_DELAY`, `MCP_MAX_RETRY_DELAY` | How often republished tools are listed again (60 s), and the retry delays for a server that is down (5 s up to 60 s) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Where OTLP goes, the Alloy receiver in the homelab; empty turns telemetry off |

A tool that reaches a backend adds its own settings, read through a connector in `config/<APP_ENV>/connector/`. `.env.example` is the reference for the full list.

Configuration files are in `config/`: `root.yml` sets the log level and lists what exists; `config/<APP_ENV>/connector/` defines the MCP server itself, telemetry and the republished servers; `operation/` the scopes and the republished servers' prefixes; `server/asgi.yml` the root path, the allowed hosts and the token check (`resource_server`).

## Why it works
- [[pycraftcore configuration]] · [[Agent toolbox sandbox]]
