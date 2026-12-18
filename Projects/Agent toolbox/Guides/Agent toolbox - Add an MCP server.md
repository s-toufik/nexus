---
type: guide
project: "[[Agent toolbox]]"
tags: [guide, agent-toolbox]
updated: 2026-12-18
---

# Agent toolbox - Add an MCP server

> Republish another MCP server's tools under a prefix, or keep only some of them.

**Where:** on your Mac, in `agent-toolbox` (and homelab-infra for the server itself) · **All guides:** [[Agent toolbox guides]]

The toolbox also republishes the tools of other MCP servers, as its own: listed in `tools/list`, called the same way, and available as functions in `python_executor` code. Each server's tools carry its prefix (`list_schemas` → `postgres_list_schemas`), and names are made valid Python (a `-` becomes `_`):

| Server | Prefix | URL variable | Transport |
|---|---|---|---|
| [Grafana MCP](https://github.com/grafana/mcp-grafana) | `grafana_` | `GRAFANA_MCP_URL` | streamable HTTP |
| [postgres-mcp](https://github.com/crystaldba/postgres-mcp) | `postgres_` | `POSTGRES_MCP_URL` | SSE |

```python
schemas = postgres_list_schemas()
rows = postgres_execute_sql(sql="SELECT schemaname, COUNT(*) FROM pg_tables GROUP BY 1")
result = {"schemas": schemas["result"], "tables": rows["result"]}
```

- A server whose URL is empty is skipped; one that doesn't answer at start-up is skipped with a warning, and its tools appear at the next start.
- What each server may do (read-only or read-write, which tools) is decided where it runs; the toolbox republishes what it offers.
- To keep only some of a server's tools, list their remote names under its operation's `tools` in `config/<APP_ENV>/operation/mcp.yml`.

**Add another server:** a connector named `external_mcp_<name>` in `config/<APP_ENV>/connector/mcp.yml` (its URL from an environment variable, `''` by default), an operation of the same name with its `prefix` in `config/<APP_ENV>/operation/mcp.yml`, both listed in `config/root.yml`, and the variable in `.env.example` and `devops/helm/values.yml`.

On the homelab, the servers themselves run in the namespace `llm`, from homelab-infra's `gitops/local/mcp` chart: grafana-mcp with a Grafana Viewer token stored at `mcp/grafana`, postgres-mcp in restricted mode with the read-only `mcp` role ([[Homelab LLM and agent]], [[Homelab - Manage secrets]]).

## Why it works
- [[Agent toolbox republished tools]] · [[Model Context Protocol]]
