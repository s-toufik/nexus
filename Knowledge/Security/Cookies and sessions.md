---
type: concept
domain: Security
level: beginner
tags: [concept, security, web]
updated: 2026-12-18
---

# Cookies and sessions

> HTTP forgets everything between requests; a **cookie** is a small value the server asks the browser to send back on every request to that site. A **session** is "this cookie = this signed-in user, until it expires".

## Why it matters
Cookies carry your identity, so their attributes decide who can steal or misuse them. Getting `Secure`, `HttpOnly`, `SameSite` and the prefixes right is a core web-security skill.

## How it works
`Set-Cookie: __Host-homelab=…; Secure; HttpOnly; SameSite=Lax; Path=/; Max-Age=28800`
| Attribute | Effect |
|---|---|
| `Secure` | Sent over HTTPS only |
| `HttpOnly` | Invisible to JavaScript (XSS can't read it) |
| `SameSite=Lax` | Not sent on cross-site sub-requests (fetch, forms POSTed from another site); sent on top-level navigations |
| `SameSite=Strict` / `None` | Never cross-site / always (needs `Secure`) |
| `Domain` | Shared with subdomains — usually avoid |
| `__Host-` prefix | Browser enforces `Secure`, `Path=/`, no `Domain`: pinned to this exact host |
| `Max-Age` / `Expires` | Lifetime |

- **Server-side session** (an ID pointing to stored data) vs **client-side** (the data itself, encrypted and signed in the cookie).
- A **token in the page** is the alternative: the app keeps an access token in the tab and sends it in a header. No cookie, so the browser never attaches it on its own.

## In our projects
- **Keycloak** keeps the sign-in session in its own cookies, on `keycloak.<tailnet>` only. They last eight hours, so a second app signs in without asking again: that's single sign-on ([[Homelab gateway and sign-in]]).
- **homelab-ui** keeps no session cookie. `oidc-client-ts` stores the tokens in the tab's session storage and sends `Authorization: Bearer` on every `/api/…` call ([[Access tokens and resource servers]]).
- **Grafana, Argo CD and OpenBao** each keep their own session cookie on their own host, after signing in through Keycloak.

## Pitfalls we met
- Cookies ignore ports but not host names. Every tool has its own `<name>.<tailnet>`, so no tool ever receives another tool's cookie.
- Disabling an account in Keycloak ends its sessions there, but a tool's own session cookie lives until it expires. Short sessions bound the delay.

## Check yourself
1. Why does the `__Host-` prefix matter, and what does it forbid?
> [!success]- Answer
> The browser enforces it: the cookie must be `Secure`, have `Path=/` and no `Domain`, so it's pinned to this exact host. A sibling subdomain or a page over plain HTTP can't set or overwrite it with a cookie of the same name.
2. You sign in to homelab-ui, then open Grafana in another tab. Why aren't you asked for your password again?
> [!success]- Answer
> Both send you to Keycloak, and Keycloak finds its own session cookie on `keycloak.<tailnet>`. It issues Grafana a code at once. The apps never share a cookie: they share the identity provider's session.

## Go further
- [MDN: using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies), [Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie).
- [OWASP session management cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html).
