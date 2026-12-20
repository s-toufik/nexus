---
type: log
date: 2026-12-20
projects: ["[[Homelab]]", "[[Agent toolbox]]"]
tags: [log, homelab, mcp, agent-toolbox]
---

# 2026-12-20 Grafana MCP refuses the toolbox

## What we did
- **Checked that the toolbox reaches its tools:** its `/actuator/health` lists each MCP server, and its log lists each scope's tools ([[Homelab - Run the LLM and agent]]).
- **Grafana was `DOWN`, and the `observation` and `security` scopes were empty.** Before the `mcp/grafana` token existed, the server wasn't running. Once it ran, it answered every call with `403 forbidden: host not allowed`: mcp-grafana 2.8.0 accepts only loopback Host headers unless `--allowed-hosts` lists others. The same request with `Host: localhost:8000` got `200`.
- The `mcp` chart now passes `--allowed-hosts grafana-mcp.<namespace>.svc:8000` (mcp chart 1.0.1, homelab-infra 2.2.3, branch `fix/grafana-mcp-host`).
- Drawing: [[Homelab - Grafana MCP refuses the toolbox.excalidraw]].

## What I learned
- [[Model Context Protocol]]: HTTP MCP servers guard against DNS rebinding by checking the Host and Origin headers; behind a Kubernetes Service, the Service name must be allowed.

## Next
- [x] Merge `fix/grafana-mcp-host` into develop.
- [x] Release homelab-infra 2.2.3.
- [x] Check the toolbox's health: `grafana` `UP`, and the `observation` and `security` scopes have tools (after [[2026-12-20 Toolbox crash on Grafana tool parameters]]).
- [ ] Watch whether the toolbox's retry loop for a server stops again: on 2026-12-19 at 00:07 it stopped without a log line.
- [ ] Let only the toolbox call the Grafana MCP server: it has no caller authentication.
