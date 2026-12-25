---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-25
---

# Homelab - Run the LLM and agent

> Use the local models and the agents, and add a model.

**Where:** your Mac or homelab-ui · **All guides:** [[Homelab guides]]

## 1. Use them
1. In the chat, pick the supervisor → it answers and calls the specialists ([[Homelab - Talk with the agents]]).
2. Forward the local router: `kubectl --context homelab -n llm port-forward svc/llm 8080:8080`
3. List the local models: `curl -s http://localhost:8080/v1/models`
   - every model, hosted and local: [[Homelab - Use the LLM gateway]]
4. Forward the toolbox: `kubectl --context homelab -n apps port-forward svc/agent-toolbox 18001:80`
5. Check each MCP server as the toolbox sees it: `curl -s http://127.0.0.1:18001/actuator/health` → every entry under `dependencies` is `UP`.
6. List each scope's tools: `kubectl --context homelab -n apps logs deploy/agent-toolbox | grep -E "Tools of scope|External MCP"` → no scope is empty.

## 2. Add a local model
1. Add it under `models:` in `gitops/local/llm/files/config.yml`, and to the `on-demand` group's members.
2. Don't give it an alias equal to its own name.
3. Release ([[Homelab - Deploy a change]]). The first request to it downloads and loads it.
4. Add it to agent-llm's catalog as `local/<model>` ([[Agent LLM - Add a model, a provider or a client]]).

## If it goes wrong
- llama-swap refuses its configuration: read `kubectl --context homelab -n llm logs deploy/llm`.
- The Grafana MCP server isn't ready: store the token at `mcp/grafana`.
- The toolbox logs `MCPError: Server returned an error response` for a server: it refuses the Host header (`403 forbidden: host not allowed`); add `<name>.<namespace>.svc:<port>` to its `--allowed-hosts` in `gitops/local/mcp/templates/mcp.yaml`.

## Why it works
- [[Homelab LLM and agent]].
