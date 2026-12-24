---
type: repository
project: "[[Homelab UI]]"
repo: https://github.com/s-toufik/homelab-ui
language: TypeScript (Angular 21)
status: active
tags: [repository, homelab, homelab-ui]
updated: 2026-12-24
---

# homelab-ui

> One Angular workspace, three apps, one image: the **portal** at `/` (Center, Today, Platform, Map), **Tasker** at `/tasker/` and **Kitchen** at `/kitchen/`, built on a shared library that holds the shell (sidebar, phone bar, ⌘K, side panels, access, themes, Appearance) and the sign-in.

How to work on it: [[Homelab UI guides]]. How it fits together: [[Homelab UI structure]].

## Layout

```text
projects/
├── common/                      the library every app is built on; knows the contracts, never a feature
│   ├── shell/                   bootstrap.ts (startShell), root/, layout/, sidebar/, phone-bar/, drawer/,
│   │                            command-palette/, appearance/, page-panel/, no-access/, session-expired/,
│   │                            application/ (provideShell, SHELL_APP, HOMELAB_FEATURES, APP_SOURCES,
│   │                            COMMAND_SOURCES, access guards), domain/ (ShellApp, HomelabFeature, themes)
│   ├── shared/                  OidcSession, HomelabApi, PortalConfig, PreferencesApi, shared UI
│   └── styles/                  styles.scss (.hl-*), _themes.scss, _skins.scss
├── portal/src/app/              ShellApp PORTAL · features: center, today, platform, map
├── tasker/src/app/              ShellApp TASKER, <base href="/tasker/"> · features: tasker, notifications
└── kitchen/src/app/             ShellApp KITCHEN, <base href="/kitchen/"> · feature: kitchen

devops/docker/                   Dockerfile, default.conf.template, 40-portal-files.sh
devops/helm/values.yml           the values its chart is built with
proxy.conf.mjs                   the dev server's proxy to HOMELAB_URL
```

Each app is a `ShellApp` (its name, its pinned pages, the way back to the portal), its routes and its features; `main.ts` is `startShell(appConfig)`. `ng test` runs the tests of the four projects; `npm run build` builds the three apps into `dist/<app>/browser`.

## How it reaches the apps

Every call goes to the page's own origin through `HomelabApi`, with the token from `OidcSession`:

| Path | App | Role | Used by |
|---|---|---|---|
| `/api/portal/v1/me/preferences` | [[portal-service]] | `app:portal` | every app (theme, Center style) |
| `/api/tasker/v1/…` | tasker-service ([[Tasker]]) | `app:tasker` | Tasker |
| `/api/notifications/v1/…` | notification-service ([[Notification service]]) | `app:notifications` | Tasker's Events |
| `/api/kitchen/v1/…` | kitchen-atelier ([[Kitchen Atelier]]) | `app:kitchen` | Kitchen |
| `/platform.json`, `/map.json` | the image itself, from `PORTAL_LINKS` and `PORTAL_MAP` | none | the portal |

`OidcSession` reads `/config.json` (issuer, client id) at start, signs in at the app's own base (`/tasker/auth/callback` for Tasker), keeps the token renewed, and exposes the person's username, groups and roles; a `401` shows the "sign in again" dialog. The three apps share the tab's session storage on one origin, so one sign-in serves them all. Tasker keeps unsaved canvases per account in `localStorage`.

## Runtime files

`40-portal-files.sh` writes the environment to `/tmp/portal/` at start, and nginx serves the files as they are, to every app:

| Variable | Served as |
|---|---|
| `OIDC_ISSUER`, `OIDC_CLIENT_ID` | `/config.json` |
| `PORTAL_LINKS` | `/platform.json`: cards with `label`, `url`, `group`, `description`, `adminOnly`, `issues` |
| `PORTAL_MAP` | `/map.json`: `nodes` (`id`, `label`, `kind`, `description`) and `edges` (`from`, `to`, `label`) |

## Path aliases

`@shell/*` and `@shared/*` (see `tsconfig.json`) resolve to `projects/common/shell` and `projects/common/shared`. Use them to reach the library; relative imports within an app.

## Knowledge it uses
[[Reverse proxy]] · [[OAuth 2.0 and OpenID Connect]] · [[Access tokens and resource servers]] · [[Single-page application]] · [[Dependency injection]] · [[Feature-first architecture]]
