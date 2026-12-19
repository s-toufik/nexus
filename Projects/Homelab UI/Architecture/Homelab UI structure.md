---
type: architecture
project: "[[Homelab UI]]"
order: 1
tags: [homelab-ui, architecture, frontend]
updated: 2026-12-18
---

# Homelab UI structure

> Three zones with one rule: **features** (one per page/backend) never import each other; the **shell** (sidebars, layout, drawer) knows only the *contract* every feature fulfils, never a feature; **shared** holds what several features use. `app.config.ts` is the only file that lists the features.

Back: [[Homelab UI]] · Next: [[Homelab UI state and streaming]]

**Do it:** [[Homelab UI - Add a page]] · [[Homelab UI - Extend a page]]

## The three zones
```text
src/app/
├── app.config.ts      the composition root: provideXxxFeature() for every feature
├── shell/             layout, nav sidebar, right panel, assistant drawer — knows HomelabFeature, never a feature
├── features/          agent, tasker, kitchen, issues, today, notifications
└── shared/            the OIDC session, the API client, preferences, shared UI
```

Inside a feature, the same layers every time ([[Feature-first architecture]]):
| Folder | Holds | Example |
|---|---|---|
| `domain/` | Types and pure functions | `stream-event.ts`, Tasker's `run.ts` |
| `application/` | State and orchestration (stores) | `AgentStore` |
| `infrastructure/` | API clients, storage | `AgentApiService`, `ConversationApiService` |
| `components/`, `pages/` | UI | `assistant-page`, `agents-page`, `composer` |

## How a feature plugs into the shell
The shell must list every page in the menu and on the Center globe without importing them. The trick is [[Dependency injection]] with a **multi provider**:
```ts
export const HOMELAB_FEATURES = new InjectionToken<readonly HomelabFeature[]>('HOMELAB_FEATURES');
export function provideHomelabFeature(describe: () => HomelabFeature): Provider {
  return { provide: HOMELAB_FEATURES, multi: true, useFactory: describe };
}
```
Each feature calls `provideHomelabFeature(...)` with its id, label, category, icon, route, health check and `adminOnly`. The shell injects `HOMELAB_FEATURES` and gets the array. Adding a page = one line in `app.config.ts`; the shell doesn't change. The same pattern gives:
- `APP_SOURCES` — things the Center and the menu list beside the pages, such as each agent the account may use;
- `COMMAND_SOURCES` — what ⌘K can find;
- `ASSISTANT_PANEL` — what the drawer lazy-loads and on which paths it hides (`/assistant`, `/agents`, `/`, `/today`, `/appearance`).

This is the dependency inversion principle in a frontend: the shell owns the abstraction, features implement it.

## Routes are lazy
`app.routes.ts` uses `loadComponent: () => import(...)` for every page: each page is its own JavaScript chunk, downloaded on first visit. A new page never grows the first download ([[Single-page application]]).

## Backend addresses and sign-in
Every call goes to the page's own origin, `/api/<app>/…`, through `HomelabApi` (`shared/infrastructure/homelab-api.ts`), which adds `Authorization: Bearer <access token>` from `OidcSession`. `OidcSession` wraps `oidc-client-ts`: it reads the issuer and client id from `/config.json` (written by nginx from `OIDC_ISSUER` and `OIDC_CLIENT_ID`), signs in with the authorization code flow and PKCE, and renews the token with its refresh token before it expires ([[OAuth 2.0 and OpenID Connect]]). A new tab has no sign-in yet (it lives in the tab's session storage): it goes to Keycloak at once, which sends it straight back while the Keycloak session lasts. It never tries a silent sign-in in a hidden iframe: the portal's Content-Security-Policy doesn't allow framing Keycloak, so the browser would block it and the page would wait 10 s for nothing.

| Build | API calls | Health dots |
|---|---|---|
| Production (the portal at `https://homelab.<tailnet>`) | `/api/<app>/…`, same origin, Bearer token | each app's `/api/<app>/actuator/health/readiness` |
| `make start` with `HOMELAB_URL` | the dev server proxies `/api`, `/config.json` and `/platform.json` to `HOMELAB_URL` | the same, through the proxy |

So on your Mac, `HOMELAB_URL=https://homelab.<tailnet> make start` gives the real apps behind `http://localhost:4200`, which the realm accepts as a redirect.

## The rules are tested
Path aliases `@shell/*`, `@features/*`, `@shared/*` make cross-zone imports visible. The rule "shell never imports a feature, a feature never imports another" is the kind of thing an [[Architecture tests|architecture test]] enforces in the Python projects.

## Check yourself
1. Why does the shell inject an array of features instead of importing them?
> [!success]- Answer
> So the shell depends on the contract (`HOMELAB_FEATURES`), never on a feature: a feature can be added or removed without touching the shell, and the shell can't reach into a feature's code. That's dependency inversion.
2. You add a Grafana-like page for a new tool. Which files change outside its feature folder?
> [!success]- Answer
> `app.routes.ts` (its lazy route) and `app.config.ts` (`provideXxxFeature()`). Its backend gets a `path` and a `role` in homelab-infra's apps registry, which give it its `/api/<app>` route and the role the page asks for ([[Homelab - Add an app]]).
3. Why does `make start` need `HOMELAB_URL`?
> [!success]- Answer
> The page calls `/api/<app>/…` and reads `/config.json` on its own origin. Without `HOMELAB_URL` the dev server has nothing behind those paths; with it, it proxies them to the portal, and the token from the realm works there as in production.

## Go further
- [Angular: dependency injection](https://angular.dev/guide/di), [multi providers / InjectionToken](https://angular.dev/api/core/InjectionToken).
- [Angular: lazy-loading routes](https://angular.dev/guide/routing/define-routes#lazily-loaded-components).
