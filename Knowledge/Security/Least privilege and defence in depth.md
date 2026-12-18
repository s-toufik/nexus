---
type: concept
domain: Security
level: beginner
tags: [concept, security]
updated: 2026-12-18
---

# Least privilege and defence in depth

> **Least privilege**: give each user and program only the access it needs, nothing more. **Defence in depth**: several independent layers, so one failing doesn't expose everything.

## Why it matters
Every system has bugs. The question isn't "can it be broken?" but "what can an attacker do once one piece is?". These two principles keep that answer small — they're the backbone of every security review.

## How it works
- **Least privilege** shows up everywhere: database roles, Kubernetes RBAC, Linux capabilities, network policies, API path allow-lists, read-only modes.
- **Defence in depth**: network → identity → authorisation → application → data → monitoring, each assuming the previous one can fail.
- **Assume breach**: design as if one component is already compromised.
- **Blast radius**: what one failure can reach; shrink it.
- **Fail closed**: when unsure, deny.

## In our projects
Look at one example from every layer in [[Homelab security model]]. Two highlights:
- Tasker's data: the tailnet lets only members reach the portal, *plus* Keycloak's password and TOTP, *plus* the `app:tasker` role checked by tasker-service on every token ([[Access tokens and resource servers]]), *plus* its owner-or-admin rule, *plus* a NetworkPolicy that admits only the namespaces `tailscale`, `apps` and `monitoring`, *plus* a database role that reaches only its own database ([[Tasker access and cards]]).
- The agents: a specialist's client holds only `tool:use`, *plus* read-only database access for `postgres-mcp` (`pg_read_all_data`, restricted mode), *plus* a Grafana Viewer token for `grafana-mcp` ([[Homelab LLM and agent]]).

## Check yourself
1. Find a place in the homelab where removing one layer would still leave the data protected.
> [!success]- Answer
> Tasker's data: remove the NetworkPolicy and a pod that calls tasker-service directly still needs a valid token with `app:tasker`; with a token, the owner-or-admin rule still hides other people's workflows. Or the agents: steer one into a bad SQL query and `postgres-mcp` still runs it with read-only rights.
2. What's the blast radius of a compromised homelab-ui container?
> [!success]- Answer
> It's an unprivileged nginx serving static files, with no Secrets and no Kubernetes token, under Pod Security `restricted`: on the cluster itself it can do little. But it serves the JavaScript every user runs. A tampered bundle runs in signed-in browsers and can call every `/api/…` route with their token, as them, admin routes included for an admin. That's why the image is built by CI from a reviewed tag, never by hand.

## Go further
- [OWASP: principle of least privilege](https://community.owasp.org/Access_Control).
- [NSA/CISA Kubernetes hardening guide](https://media.defense.gov/2022/Aug/29/2003066362/-1/-1/0/CTR_KUBERNETES_HARDENING_GUIDANCE_1.2_20220829.PDF).
