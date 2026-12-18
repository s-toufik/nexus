---
type: concept
domain: Networking
level: beginner
tags: [concept, networking]
updated: 2026-12-18
---

# Reverse proxy

> A server that receives clients' requests and forwards them to the right backend, then sends the answer back. Clients see one address; behind it, many services.

## Why it matters
A single entry point is where you put everything every service needs but shouldn't implement itself: TLS, authentication, routing, header hygiene, rate limits, logs. It's the "front door" pattern of almost every production system (Nginx, Envoy, Traefik, cloud load balancers, Kubernetes Ingress controllers).

## How it works
- **Routing** by host, port and path: `/api/tasker` → tasker-service, `/` → homelab-ui.
- **Header handling**: adds `X-Forwarded-For/Proto/Host` so backends know the original request; can remove or set headers.
- **Path prefixes**: either the proxy strips the prefix before forwarding, or the backend knows it is mounted under one (a *root path*) and serves its routes below it.
- **Streaming**: a proxy that buffers responses breaks server-sent events and LLM tokens; it must pass bytes on as they come.
- **Forward proxy** (the opposite): sits in front of *clients* going out.

## In our projects
- The [[Tailscale Kubernetes operator]]'s `ingress` proxy group is the reverse proxy of the whole homelab: it terminates TLS for every `<name>.<tailnet>` with Tailscale's certificate and forwards to the Ingress's Services ([[Homelab gateway and sign-in]]).
- The `portal` chart's Ingress `homelab` routes by path on one name: `/` → homelab-ui, `/api/portal` → portal-service, `/api/tasker` → tasker-service, and so on, from the apps registry.
- The prefix is **not** stripped: each app gets its path as `APP_ROOT_PATH`, and pycraftcore's `RootPathMiddleware` serves the routes below it.
- Authentication is **not** in the proxy: each app checks the bearer token itself ([[Access tokens and resource servers]]). The proxy only decides who can reach the name at all, through the tailnet policy.
- Inside homelab-ui's image, nginx is a second, tiny proxy: it serves the static files and answers every unknown path with `index.html` ([[Single-page application]]).

## Pitfalls we met
- Backends that check the `Host` header (agent-toolbox's MCP server) see the public name: its `TOOLBOX_ALLOWED_HOSTS` lists `homelab.<tailnet>` next to its in-cluster name.
- An Ingress rule with a short host is ignored: the operator serves only `<name>.<tailnet>`.

## Check yourself
1. Why does each app check its own token instead of trusting the proxy to sign people in?
> [!success]- Answer
> A check in the proxy protects only what goes through the proxy. Pods inside the cluster, and a NetworkPolicy mistake, would reach the app without it, and an app that trusts identity headers can be fooled by a forged one. A token checked by the app holds whatever path the request took.
2. Why tell the app its root path rather than strip the prefix in the proxy?
> [!success]- Answer
> The app builds links, redirects and its OpenAPI document from its own paths. If the proxy strips `/api/tasker`, the app thinks it lives at `/` and every link it builds is wrong behind the proxy. Knowing its root path, it serves the same routes and writes the right links.

## Go further
- [Cloudflare: what is a reverse proxy?](https://www.cloudflare.com/learning/cdn/glossary/reverse-proxy/)
- [Kubernetes: Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/).
- [FastAPI: behind a proxy](https://fastapi.tiangolo.com/advanced/behind-a-proxy/) — the root path.
