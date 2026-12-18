---
type: repository
project: "[[Homelab UI]]"
repo: https://github.com/s-toufik/homelab-ui
language: TypeScript (Angular 21)
status: active
tags: [repository, homelab, homelab-ui]
updated: 2026-12-18
---

# homelab-ui

> The homelab's portal: a left sidebar for navigating between pages, a right sidebar for the current page's settings, an assistant drawer beside the pages, and one feature per app, each calling its app's API with the signed-in person's token.

Built with Angular 21 (standalone components, signals, zoneless) using a feature-first, layered structure: each page under `features/` owns its `domain` (types), `application` (state/orchestration), `infrastructure` (API clients), and `components`/`pages` (UI), and never reaches into another feature. Cross-cutting app chrome — the sidebars, the drawer, the Center, ⌘K — lives in `shell/`; what several features use lives in `shared/`.

How to work on it: [[Homelab UI guides]]. How it fits together: [[Homelab UI structure]].

## Layout

```text
src/app/
├── app.ts / app.routes.ts       -- bootstraps the layout, declares the lazy routes and their role guards
├── app.config.ts                -- the only place that lists the features (provideXxxFeature())
│
├── shell/                       -- app chrome; knows the feature contract, never a feature
│   ├── layout/, sidebar/, phone-bar/, page-panel/, drawer/, assistant-drawer/
│   ├── center/                  -- `/`: the globe of pages, in five styles
│   ├── appearance/              -- `/appearance`: theme, Center style, agent cast
│   ├── command-palette/         -- ⌘K
│   ├── session-expired/         -- the "sign in again" banner after a 401
│   ├── application/             -- HOMELAB_FEATURES, APP_SOURCES, COMMAND_SOURCES, ASSISTANT_PANEL,
│   │                               AccessStore and its guards, feature status, theme and layout stores
│   └── domain/                  -- feature and app contracts, themes, Center styles, the agent cast
│
├── features/
│   ├── agent/                   -- `/assistant`, `/agents`: conversations, the stream, activity
│   ├── tasker/                  -- `/tasker`: the canvas editor, workflows, events, admin
│   ├── kitchen/                 -- `/kitchen`: recipes and ingredients
│   ├── issues/                  -- `/issues`: report and triage, on portal-service
│   ├── today/                   -- `/today`: the briefing
│   └── notifications/           -- notification-service's client, used by Tasker's Events
│
└── shared/
    ├── infrastructure/          -- OidcSession (oidc-client-ts), HomelabApi, portal config and preferences API
    ├── application/             -- PreferencesStore: theme, Center style, cast, saved on the account
    └── ui/                      -- page header, side pane, delete button, scroll lock, swarm avatar

devops/docker/                   -- Dockerfile, nginx's default.conf.template
devops/helm/values.yml           -- the values its chart is built with
proxy.conf.mjs                   -- the dev server's proxy to HOMELAB_URL
```

## How it reaches the apps

Every call goes to the page's own origin through `HomelabApi`, with the token from `OidcSession`:

| Path | App | Role |
|---|---|---|
| `/api/agents/<name>/v1/…` | each agent ([[Agent runtime]]) | `agent:<name>` |
| `/api/tasker/v1/…` | tasker-service ([[Tasker]]) | `app:tasker` |
| `/api/notifications/v1/…` | notification-service ([[Notification service]]) | `app:notifications` |
| `/api/kitchen/v1/…` | kitchen-atelier ([[Kitchen Atelier]]) | `app:kitchen` |
| `/api/portal/v1/…` | portal-service: preferences, issues | `app:portal`, `app:issues` |

`OidcSession` reads `/config.json` (issuer, client id) at start-up, completes or starts the sign-in, keeps the token renewed, and exposes the person's username, groups and roles; a `401` shows the "sign in again" banner instead of reloading. Tasker keeps unsaved canvases per account in `localStorage` (`homelab-ui.tasker.workspace.<account>`).

## The assistant drawer

The agent feature registers the drawer's content with `provideAssistantPanel({ load, hiddenOn })` in `agent.feature.ts`; the shell loads it lazily the first time the drawer opens. The drawer uses the same root `AgentStore` as the Assistant page, so both show one conversation. To hide the drawer on another page, add its path to `hiddenOn`.

## Answer details

The agent's `final` event carries a `metadata` object. The store keeps it on the answer as it is (`domain/answer-metadata.ts` only turns every value into text and drops empty ones), and the message component shows it in two ways:
```text
 final event ─► metadata ─► answerMetadata() ─► ChatMessage.metadata
                                                  │
                    ┌─────────────────────────────┴───────────────────────┐
                    ▼                                                     ▼
   usageSummary(): "(21s · ↑ 9.9k · ↓ 642 tokens)"      metadataEntries(): every key, in the
   from elapsed_time, input_tokens, output_tokens       agent's order, labelled from its name
   (missing ones are left out)                          (shown under the arrow)
```

## Path aliases

`@shell/*`, `@features/*`, `@shared/*` (see `tsconfig.json`) resolve to `src/app/shell`, `src/app/features`, `src/app/shared`. Use them for cross-boundary imports (a feature importing shell code, for instance); use relative imports for anything within the same feature.

## Knowledge it uses
[[Reverse proxy]] · [[OAuth 2.0 and OpenID Connect]] · [[Access tokens and resource servers]] · [[Server-sent events]] · [[Single-page application]] · [[OpenAI-compatible API]]
