---
type: concept
domain: Security
level: intermediate
tags: [concept, security, web]
updated: 2026-12-18
---

# CSRF

> Cross-site request forgery: a page on another site makes *your* browser send a request to *your* app — with your cookies attached — to do something you didn't intend.

## Why it matters
Cookie-based sessions are sent automatically. Without a defence, any web page you visit could POST "delete this", "unload that model", "restart that pod" to your homelab while you're signed in.

## How it works
- The attack needs: a state-changing request, authenticated by cookie only, with parameters the attacker can guess.
- **Defences**:
  - `SameSite=Lax/Strict` cookies — cross-site sub-requests carry no cookie ([[Cookies and sessions]]).
  - **A custom header** on writes: a cross-site page *can* call `fetch()` with a custom header only if the target answers a CORS preflight allowing it; ours doesn't, so the browser never sends the request.
  - CSRF tokens (a secret per session in forms).
  - Checking `Origin` / `Sec-Fetch-Site`.
- Never change state on `GET`.

## In our projects
- The homelab's APIs are called with `Authorization: Bearer`, not a cookie ([[Access tokens and resource servers]]). A browser never adds that header on its own, so a page on another site can't make your browser call `/api/…` as you: CSRF has nothing to ride on.
- **Keycloak** uses cookies for its own sign-in pages, and protects its forms with the `state` parameter and its own form tokens.
- The `state` parameter of the OIDC flow is the same defence for the redirect back to homelab-ui: it ties the answer to the request that started it ([[OAuth 2.0 and OpenID Connect]]).

## Check yourself
1. Why are APIs that take a bearer token safe from CSRF, and what would bring the risk back?
> [!success]- Answer
> CSRF works because the browser attaches cookies automatically. A bearer token sits in the page's storage, and only the page's own code adds it to a request. Moving the token into a cookie, or accepting a cookie as an alternative, would bring the risk back.
2. Why must `GET` never change state?
> [!success]- Answer
> Browsers and other sites send GETs freely: links, images, prefetching, crawlers, a cross-site navigation that carries a `SameSite=Lax` cookie. A GET that changes state can be triggered by any of them, and none of the write defences apply.

## Go further
- [OWASP: CSRF](https://community.owasp.org/attacks/csrf), [CSRF prevention cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html).
- [MDN: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) — preflight requests.
