---
type: architecture
project: "[[Homelab UI]]"
order: 1
tags: [homelab-ui, architecture, frontend]
updated: 2026-12-24
---

# Homelab UI structure

> One Angular workspace: a library, **common**, holds the shell every app is built on and the code they share; three apps, **portal**, **tasker** and **kitchen**, each give the shell a `ShellApp` (name, pinned pages, way back to the portal), their routes and their features. The rule is the same at every level: the shell knows the *contracts*, never a feature; a feature never imports another.

Back: [[Homelab UI]] · Next: [[Homelab UI state and streaming]]

**Do it:** [[Homelab UI - Add a page]] · [[Homelab UI - Extend a page]]

## The workspace
```text
projects/
├── common/                 library: built by none, used by all
│   ├── shell/              ShellRoot, layout, sidebar, phone bar, ⌘K, Appearance, NoAccess,
│   │                       startShell, provideShell, HOMELAB_FEATURES, APP_SOURCES, access guards
│   ├── shared/             OidcSession, HomelabApi, PortalConfig, preferences, shared UI
│   └── styles/             the .hl-* classes, the themes, the Storybook skins
├── portal/    ── ShellApp PORTAL  ── center, today, platform, map            served at /
├── tasker/    ── ShellApp TASKER  ── tasker, notifications                   served at /tasker/
└── kitchen/   ── ShellApp KITCHEN ── kitchen                                 served at /kitchen/
```

Inside a feature, the same layers every time ([[Feature-first architecture]]):
| Folder | Holds | Example |
|---|---|---|
| `domain/` | Types and pure functions | `service-map.ts`, Tasker's `run.ts` |
| `application/` | State and orchestration (stores) | `ServiceMapStore`, `PlatformLinksStore` |
| `infrastructure/` | API clients and the files the image serves | `ServiceMapRepository`, `KitchenApiService` |
| `components/`, `pages/` | UI | `map-page`, `platform-page` |

## An app is three files
```ts
export const TASKER: ShellApp = { name: 'Tasker', portalUrl: '/', pinned: [/* Editor, Workflows, Events, Admin */] };
export const appConfig: ApplicationConfig = { providers: [provideShell(TASKER), provideRouter(routes), provideTaskerFeature()] };
startShell(appConfig);
```
- `startShell` reads `/config.json` (issuer, client id) before anything starts, then boots `ShellRoot` with the config.
- `provideShell(app)` signs in and loads the preferences before the first page, and gives the shell the `ShellApp`: the sidebar lists its pinned pages, the phone bar its title, and **Homelab** leads back to `portalUrl`.
- Each app's routes put its pages under one `canMatch: requireAccess(...)`; without the role, the route falls through to `NoAccess`, which says which role opens the app.

## How a feature plugs into the shell
The shell lists every page in the menu and on Center without importing them, through [[Dependency injection]] with **multi providers**:
```ts
export const HOMELAB_FEATURES = new InjectionToken<readonly HomelabFeature[]>('HOMELAB_FEATURES');
export function provideHomelabFeature(describe: () => HomelabFeature): Provider {
  return { provide: HOMELAB_FEATURES, multi: true, useFactory: describe };
}
```
- `HOMELAB_FEATURES` — each page's id, label, category, icon, route and `adminOnly`.
- `APP_SOURCES` — what the menu, Today and Center list beside the pages: the **Apps** cards of `/platform.json`.
- `COMMAND_SOURCES` — what ⌘K can find.

The shell owns the abstraction, features implement it: dependency inversion in a frontend.

## Routes are lazy
Every page is `loadComponent: () => import(...)`: its own chunk, downloaded on first visit ([[Single-page application]]).

## One origin, three base paths
nginx serves the portal at `/`, Tasker at `/tasker/` and Kitchen at `/kitchen/`, each with its own `index.html` and `<base href>`. On one origin they share the tab's session storage, so one Keycloak sign-in serves all three; each app's sign-in returns to its own base path. Every call goes to `/api/<app>/…` on that origin through `HomelabApi`, with `Authorization: Bearer <access token>` ([[OAuth 2.0 and OpenID Connect]]). A new tab has no sign-in yet: it goes to Keycloak at once, which sends it straight back while the Keycloak session lasts.

| Build | API calls |
|---|---|
| Production (`https://homelab.<tailnet>`) | `/api/<app>/…`, same origin, Bearer token |
| `make start APP=<app>` with `HOMELAB_URL` | the dev server proxies `/api`, `/config.json`, `/platform.json` and `/map.json` to `HOMELAB_URL` |

## The rules are tested
Path aliases `@shell/*` and `@shared/*` make reaching into the library visible; an app never imports another app. `ng test` runs the tests of the four projects.

## Check yourself
1. Why is Tasker its own app instead of a page of the portal?
> [!success]- Answer
> It has its own pages (Editor, Workflows, Events, Admin), its own role and its own sidebar. As its own app it downloads only its code, can be opened alone at `/tasker/`, and the portal's menu stays the way in, not a container for every app's pages.
2. How does Tasker know the person is signed in when they come from the portal?
> [!success]- Answer
> The three apps share one origin, so they share the tab's session storage, where `oidc-client-ts` keeps the sign-in. A new tab signs in again, straight back from Keycloak while its session lasts.
3. You add a page to the portal. Which files change outside its feature folder?
> [!success]- Answer
> `projects/portal/src/app/app.routes.ts` (its lazy route) and `app.config.ts` (`provideXxxFeature()`). Its backend gets a `path` and a `role` in homelab-infra's apps registry ([[Homelab - Add an app]]).

## Go further
- [Angular: workspace and project files](https://angular.dev/reference/configs/file-structure).
- [Angular: dependency injection](https://angular.dev/guide/di), [InjectionToken](https://angular.dev/api/core/InjectionToken).
