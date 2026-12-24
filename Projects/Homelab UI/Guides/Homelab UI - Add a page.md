---
type: guide
project: "[[Homelab UI]]"
tags: [guide, homelab-ui]
updated: 2026-12-24
---

# Homelab UI - Add a page

> Add a page to the portal, Tasker or Kitchen, or a new app to the workspace.

**Where:** on your Mac, in `homelab-ui` · **All guides:** [[Homelab UI guides]]

Worked example: a `Metrics` page in the portal. Substitute your own name throughout.

## 1. Make the feature folder
1. Make `projects/portal/src/app/features/metrics/` with only the layers it needs:

   ```text
   features/metrics/
   ├── domain/
   ├── application/
   ├── infrastructure/     only if the page reads a backend or a file
   └── pages/metrics-page/
   ```

2. Check: `today` has only `domain` and `pages`; no empty folder.

## 2. Build the page component
1. Write `pages/metrics-page/metrics-page.ts`:

   ```ts
   import { Component } from '@angular/core';

   @Component({
     selector: 'app-metrics-page',
     templateUrl: './metrics-page.html',
     styleUrl: './metrics-page.scss',
   })
   export class MetricsPage {}
   ```

2. Wrap the template in `<div class="hl-page">` and start it with `<app-page-header>`, like `platform-page.html`.

## 3. Register the route
1. In `projects/portal/src/app/app.routes.ts`:

   ```ts
   {
     path: 'metrics',
     loadComponent: () =>
       import('./features/metrics/pages/metrics-page/metrics-page').then((m) => m.MetricsPage),
   },
   ```

2. Behind a role: add `canMatch: [requireAccess('app:metrics')]`.

## 4. Register the feature
1. Write `features/metrics/metrics.feature.ts`:

   ```ts
   export function provideMetricsFeature(): Provider {
     return provideHomelabFeature(() => ({
       id: 'metrics',
       label: 'Metrics',
       description: 'Host and container metrics.',
       category: 'Operate',
       hue: 'blue',
       icon: ['M4 20V10M10 20V4M16 20v-7M22 20H2'],
       entry: { kind: 'page', path: '/metrics' },
     }));
   }
   ```

2. List `provideMetricsFeature()` in `projects/portal/src/app/app.config.ts`.
3. Admins only: `adminOnly: true`.

## 5. A page of Tasker or Kitchen instead
1. Make the feature folder under `projects/<app>/src/app/features/`.
2. Add the page to the app's pinned pages in `projects/<app>/src/app/<app>-app.ts`.
3. Add its route among the children of `''` in `projects/<app>/src/app/app.routes.ts`, behind the app's role.

## 6. Add an app instead
1. Copy `projects/kitchen/` to `projects/<app>/`: `<base href="/<app>/">` in `src/index.html`, its `ShellApp` with `portalUrl: '/'`, `app.config.ts` with `provideShell(...)`, `app.routes.ts` with its pages behind its role and the no-access page last.
2. Add it to `angular.json` like `kitchen`, to `build` in `package.json`, and to the Dockerfile.
3. Add its `location = /<app>` and `location /<app>/` blocks in `devops/docker/default.conf.template`.
4. In homelab-infra, give it a card in the `Apps` group of `PORTAL_LINKS` ([[Homelab - Add an app#Put it on the portal]]).

## 7. Verify
1. Run: `HOMELAB_URL=https://homelab.<tailnet> make start APP=portal`
   - raw: `HOMELAB_URL=https://homelab.<tailnet> npx ng serve portal`
2. Check: `http://localhost:4200` lists the page in the sidebar and on Center, `/metrics` opens it.
3. Run: `make check`
   - raw: `npm run format:check && npm run lint && npm run typecheck && npm run test:ci`

## If it goes wrong
- The page calls a backend: [[Homelab UI - Extend a page#Call a new API]].
- The route opens the no-access page: the account lacks the role in `canMatch`.

## Why it works
- [[Homelab UI structure]] — the workspace, the feature contract, why the shell never imports a feature.
- [[Feature-first architecture]] · [[Angular]] · [[Dependency injection]]
