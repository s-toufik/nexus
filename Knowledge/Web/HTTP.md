---
type: concept
domain: Web
level: beginner
tags: [concept, web]
updated: 2026-12-18
---

# HTTP

> The language browsers, apps and services speak: a client sends a **request** (method, path, headers, optional body); the server answers with a **response** (status code, headers, optional body). Every API, page and tool call in our projects is HTTP underneath.

## Why it matters
Most bugs you'll debug at the edges — a 401, a 403, a 406, a CORS error, a stream that stalls — are HTTP details. Reading a raw exchange fluently is a core skill.

## How it works
```text
POST /v1/api2a HTTP/1.1                 ← method, path, version
Host: agent-runtime:8000                 ← headers
Content-Type: application/json
X-Request-ID: my-conversation

{"message": "hi", "model_name": "qwen3-8b", "request_id": "my-conversation"}   ← body

HTTP/1.1 200 OK                          ← status
Content-Type: text/event-stream
…
```
| Methods | Meaning | Safe? Idempotent? |
|---|---|---|
| GET | read | safe, idempotent |
| POST | create / run something | neither |
| PUT | replace | idempotent |
| PATCH | change part | neither (usually) |
| DELETE | remove | idempotent |

| Status | Means | Ours |
|---|---|---|
| 2xx | success (200 OK, 201 Created, 202 Accepted, 204 No Content) | 201 when portal-service files an issue |
| 3xx | go elsewhere (302 redirect, 304 not modified) | redirect to the sign-in page |
| 4xx | your request is wrong (400, 401 not signed in, 403 forbidden, 404, 405 method, 406 can't produce the `Accept`ed type, 421 wrong host, 422 invalid body, 429 slow down) | 403 without `X-Homelab-Request`; 421 at the toolbox |
| 5xx | the server failed (500, 502 bad gateway, 503 unavailable, 504 timeout) | 503 from readiness before boot |

- **Headers that matter here:** `Host` (which site), `Cookie`/`Set-Cookie`, `Authorization`, `Content-Type`/`Accept`, `Origin`, `X-Forwarded-*`, `X-Request-ID`.
- **HTTP/1.1 vs 2 vs 3:** same semantics; 2 multiplexes many requests on one connection; 3 runs over QUIC (UDP).
- **Stateless:** each request stands alone; sessions are built on cookies or tokens ([[Cookies and sessions]]).
- Tools: `curl -v` (see everything), `curl -N` (don't buffer a stream), the browser's network tab.

## In our projects
- The Tailscale ingress proxy picks the site by host (`homelab`, `grafana`…), then the portal's Ingress routes by path ([[Homelab gateway and sign-in]]).
- Every call to an app carries `Authorization: Bearer <token>`: 401 without a valid token, 403 without the app's role ([[Access tokens and resource servers]]).
- The agent streams over one long HTTP response ([[Server-sent events]]).
- Port 80 on every tailnet address answers only with a redirect to HTTPS.

## Check yourself
1. What's the difference between 401 and 403?
> [!success]- Answer
> 401: you aren't authenticated (not signed in, or the credentials are missing or invalid); signing in may help. 403: you are known but not allowed; signing in again won't change it.
2. Why is PUT idempotent but POST not, and why does that matter for retries ([[Retry and backoff]])?
> [!success]- Answer
> PUT says "the resource is now this": sending it twice leaves the same state. POST says "do this": twice may create two orders. So a retry is safe for PUT, and for POST only with an idempotency key.
3. Which header tells a proxy which site you want when several share one IP?
> [!success]- Answer
> `Host` (and SNI during the TLS handshake for HTTPS).

## Go further
- [MDN: an overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview), [HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status).
- [Julia Evans: HTTP zine](https://wizardzines.com/zines/http/).
