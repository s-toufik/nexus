---
type: architecture
project: "[[Homelab UI]]"
order: 2
tags: [homelab-ui, architecture, frontend]
updated: 2026-12-24
---

# Homelab UI state and streaming

> State lives in small **signal stores** (`@Injectable({ providedIn: 'root' })` classes holding signals). Every call to an app goes through one client, `HomelabApi`, which adds the access token and a timeout and turns `401` into "sign in again". Long work is followed by polling with an async generator; the only stream left is the chat's, outside homelab-ui.

Previous: [[Homelab UI structure]] · Next: [[Homelab UI chat]]

**Do it:** [[Homelab UI - Extend a page]]

## Signal stores
A store holds `signal`s and `computed`s derived from them; templates read them, and Angular updates exactly what depends on what changed — no zone.js ([[Signals]]).
```ts
readonly groups = computed(() => matching(visibleGroups(this.links(), this.session.isAdmin()), this.query()));
```
| Store | Holds | Reads |
|---|---|---|
| `PreferencesStore` (common) | theme and Center style, on the account | `/api/portal/v1/me/preferences`, a copy in `localStorage` |
| `AppsStore` (common) | the apps open to you, and the pages | `APP_SOURCES`, `HOMELAB_FEATURES`, `AccessStore` |
| `PlatformLinksStore` (portal) | the cards, the filter, the group shown | `/platform.json` |
| `ServiceMapStore` (portal) | the map and the service picked | `/map.json` |
| Tasker's and Kitchen's stores | workflows, runs, recipes | their apps' APIs |

## One client for every app: `HomelabApi`
Every feature's API service calls `HomelabApi.json()/text()/send()`:
- adds `Authorization: Bearer <access token>` from `OidcSession` ([[Access tokens and resource servers]]);
- `AbortSignal.timeout(15 s)` combined with the caller's signal (`AbortSignal.any`);
- on `401`: `OidcSession.expired` shows the "sign in again" dialog; on `403`: "You don't have access to this";
- turns error bodies into one readable message (`HomelabApiError`).

`OidcSession` wraps `oidc-client-ts`'s `UserManager`: at start it completes the sign-in redirect or starts one, renews the token with its refresh token, and reads the person's username, `groups` and `roles`. `isAdmin` is membership of `homelab-admins`; `AccessStore` decides from the roles which pages and apps to show ([[OAuth 2.0 and OpenID Connect]]).

## Following a run
Tasker follows a run by asking `GET /api/tasker/v1/runs/{id}` every 1.5 s until it settles. `RunLauncher.follow` is an `async *` generator, so the store does `for await (const run of launcher.follow(id))` and updates the run's signals per answer; polling, waiting and the time limit live in one place ([[Homelab UI Tasker]]). The Workflows and Events pages refresh on an interval cleared by `DestroyRef` when the page closes.

The chat's stream is Open WebUI's own, fed by chat-bridge from the agents' [[Server-sent events]] ([[Homelab UI chat]]).

## Check yourself
1. Why does the theme change in Tasker when it is picked on the portal?
> [!success]- Answer
> `PreferencesStore` saves it on the account with portal-service, and every app loads the preferences in `provideShell` before its first page. The `localStorage` copy paints the theme before the call answers.
2. Why is following a run an async generator instead of a timer in the store?
> [!success]- Answer
> The generator owns the loop: ask, wait, stop when the run settles or the time limit passes. The store only reads what it yields, and the spec injects the wait, so it runs without real timers.
3. Why is a cross-site request forgery no threat to these calls?
> [!success]- Answer
> The apps read who you are from the `Authorization` header, never from a cookie. A page on another site can make your browser send a request, but it can't read the token this origin keeps, so its request arrives without one and gets `401` ([[CSRF]]).

## Go further
- [Angular signals](https://angular.dev/guide/signals).
- [MDN: AbortSignal.any](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/any_static), [async generators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function*).
