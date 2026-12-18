---
type: guide
project: "[[Agent toolbox]]"
tags: [guide, agent-toolbox]
updated: 2026-12-18
---

# Agent toolbox - Connect a client

> Point an MCP client — the agent, the MCP Inspector, Postman — at the toolbox, with a token, past the allowed-hosts check.

**Where:** on the client's machine · **All guides:** [[Agent toolbox guides]]

Point the client's MCP connector at `http://<host>:<port>/mcp` (or `/mcp/<scope>`) with the `streamable_http` transport, and send `Authorization: Bearer <token>`: a Keycloak access token with the role `tool:use` ([[Access tokens and resource servers]]). The homelab agent's connector, whose token comes from the agent's own client credentials:

```yaml
toolbox:
  name: toolbox
  type: mcp
  base_url: ${oc.env:TOOLBOX_URL}
  timeout: 30
  transport: streamable_http
  auth:
    type: none
```

`auth: none` here means the connector adds no credentials of its own: the agent wraps the client with pycraftcore's `AccessTokenAuth`, which adds its client-credentials token to every call.

To try the tools by hand, the MCP Inspector works against the same URL, with the token as a Bearer header:

```bash
npx @modelcontextprotocol/inspector
```

**Allowed hosts.** Only requests whose `Host` matches `TOOLBOX_URL` are accepted (protection against DNS rebinding); any other host gets `421 Invalid Host header`. When clients reach the toolbox under another name — the portal's name, the in-cluster Service, a tool like Postman — list it in `TOOLBOX_ALLOWED_HOSTS` rather than changing `TOOLBOX_URL`.

## If it goes wrong
- `421 Invalid Host header`: add the host to `TOOLBOX_ALLOWED_HOSTS`; on the homelab see [[Homelab - Troubleshooting]].
- `401`: no token, or an expired one; `403`: the token lacks the role `tool:use`.

## Why it works
- [[Model Context Protocol]] — transports and DNS-rebinding protection.
- [[Agent toolbox layers]]
