---
type: path
track: Applications
time: ~9 h
projects: ["[[Homelab UI]]"]
tags: [path]
updated: 2026-12-24
---

# Path - The frontend

> **Goal:** read and extend homelab-ui confidently: how an Angular workspace is organised, how state flows, how its editor works, how it's tested and shipped.
> **Time:** ~9 h.
> **Before:** [[Path - Tour of Homelab UI]] · [[Path - Networks you can reason about]]. **Then:** [[Path - Models]]. **All paths:** [[Paths]]

## Principles → projects
| Principle | Where it lives in our projects |
|---|---|
| Single-page app, lazy routes | `app.routes.ts`, the nginx image |
| Components and DI | standalone components, `inject()`, `HOMELAB_FEATURES` |
| Reactive state with signals | `ThemeStore`, `PlatformLinksStore`, Tasker's stores |
| Feature-first layers | `features/<page>/{domain,application,infrastructure,pages}` |
| Ports on the frontend | Tasker's `CanvasEngine` |
| Tests next to the code | `*.spec.ts`, vitest |

## Warm-up (optional)
1. Why does `/api/*` answer 401 instead of redirecting?
> [!success]- Answer
> It's called by the app's `fetch()`; a 401 lets the app send the browser to sign in.

## 1. An app in the browser · ~1.5 h

### Learn
**Definitions**
- **SPA** — one HTML page; the router swaps views; data from APIs ([[Single-page application]]).
- **Component** — a class + template + styles; **standalone** lists its own imports ([[Angular]]).
- **Template syntax** — `{{ value }}`, `[prop]="expr"`, `(event)="handler()"`, `@if`, `@for`.
- **Bundle / chunk** — the built JavaScript; lazy routes produce one chunk per page.
- **Zoneless** — change detection driven by signals, without zone.js patching every async call.

**How it works** — `ng build` compiles TypeScript and templates into static files; nginx serves them; the browser loads `index.html`, the main bundle, then each page's chunk on first visit.

**Example from our projects** — a lazy route (`app.routes.ts`):
```ts
{
  path: 'metrics',
  loadComponent: () =>
    import('./features/prometheus/pages/metrics-page/metrics-page').then((m) => m.MetricsPage),
},
```

**Common mistake** — eager-importing pages in the routes file: the first load downloads every page.

### Do (in `homelab-ui`)
1. `make install`, then `HOMELAB_URL=https://homelab.<tailnet> make start` (raw: `HOMELAB_URL=https://homelab.<tailnet> npm start`) → `http://localhost:4200`, signed in with your own account, every page working against the homelab's apps.
2. Devtools → Network: navigate to Kitchen → a new chunk loads.

### Check
1. The app runs on `localhost`, yet signs in with the homelab's Keycloak and calls its apps. How?
> [!success]- Answer
> The dev server proxies `/api`, `/config.json` and `/platform.json` to `HOMELAB_URL`, so the browser still calls one origin. The `portal` client accepts `http://localhost:4200` as a redirect because the keycloak chart of homelab-infra lists it in `portal.localOrigins`.

## 2. Structure · ~1.5 h

### Learn
**Definitions**
- **Shell** — app chrome shared by every app of the workspace: layout, menu, side panels, ⌘K ([[Homelab UI structure]]).
- **Feature contract** — `HomelabFeature`: what a page tells the shell.
- **Multi provider** — many providers adding to one injection token's array ([[Dependency injection]]).

**Example from our projects** — the contract (`shell/domain/homelab-feature.ts`) and the token:
```ts
export interface HomelabFeature {
  id: string;
  label: string;
  description: string;
  icon: FeatureIcon;
  color: string;
  category: FeatureCategory;
  entry: FeatureEntry;
  adminOnly?: boolean;
  checkHealth?: () => Promise<boolean>;
}
export const HOMELAB_FEATURES = new InjectionToken<readonly HomelabFeature[]>('HOMELAB_FEATURES');
export function provideHomelabFeature(describe: () => HomelabFeature): Provider {
  return { provide: HOMELAB_FEATURES, multi: true, useFactory: describe };
}
```

**Common mistake** — a feature importing another feature: the rule erodes; shared code goes to `shared/`.

### Do
👀 `app.config.ts`; `features/kafka-ui/` and `kafka-ui.feature.ts`.

### Check
1. How does the menu list Platform without the shell importing it?
> [!success]- Answer
> Platform registers with `provideHomelabFeature(...)`, a multi provider for `HOMELAB_FEATURES`; the shell injects the token and gets every registered feature.

## 3. State · ~2 h

### Learn
**Definitions**
- **signal / computed / effect** — a reactive value / a derived one / a side effect on change ([[Signals]]).
- **Root singleton** — `@Injectable({ providedIn: 'root' })`: one instance for the whole app.
- **Async generator** — a function that `yield`s values over time, read with `for await`; Tasker follows a run with one.

**Example from our projects** — `ThemeStore` (`projects/common/shell/application/theme.store.ts`, excerpt):
```ts
readonly choice = computed<ThemeChoice>(() => {
  const theme = this.preferences.preferences().theme;
  return isThemeChoice(theme) ? theme : DEFAULT_THEME_PREFERENCES.theme;
});
readonly prefersDark = signal(this.query?.matches ?? false);
readonly active = computed<ThemeId>(() => resolveTheme(this.choice(), this.prefersDark()));

constructor() {
  effect(() => {
    globalThis.document?.documentElement?.setAttribute('data-theme', this.choice());
  });
}
```
`active` recomputes only when the saved choice or the device's dark mode changes; the `effect` writes the theme to the page, the outside world, whenever the choice changes. How the chat streams: [[Path - Tour of Homelab UI]], lesson 5.

**Common mistake** — using `effect` to derive state (setting one signal from another): use `computed`.

### Do
👀 `projects/portal/src/app/features/platform/application/platform-links.store.ts` and `domain/platform-link.ts`; on Platform, type in the filter and watch the groups follow.

### Check
1. Why does the Platform page need no code to refresh the groups when you type?
> [!success]- Answer
> The groups are a `computed` over the links, the admin flag and the query signals; whenever one changes, Angular recomputes it and re-renders what reads it.

## 4. An editor that runs on the server · ~2 h

### Learn
**Definitions**
- **Graph** — cards (nodes) and connections (edges); the page edits it, tasker-service runs it ([[Tasker]]).
- **Async generator** — `async function*`: a function that `yield`s values over time; the caller reads them with `for await`.
- **Polling** — asking again at an interval until the answer settles; fine for one run on one page.
- **Port (frontend)** — `CanvasEngine`, `RUN_REPOSITORY`: interfaces the page uses; Rete.js and tasker-service are their adapters ([[Homelab UI Tasker]]).

**Example from our projects** — `RunLauncher.follow` (`features/tasker/application/run-launcher.ts`):
```ts
async *follow(runId: string): AsyncGenerator<RunDetail> {
  for (let elapsed = 0; elapsed <= FOLLOW_LIMIT_MS; elapsed += POLL_INTERVAL_MS) {
    const detail = await this.runs.get(runId);
    yield detail;
    if (isSettled(detail.status)) return;
    await this.wait(POLL_INTERVAL_MS);
  }
  throw new RunStillGoingError();
}
```
1. `this.runs` is the `RUN_REPOSITORY` port: the launcher never builds a URL.
2. `yield detail` hands each state to the store, which lights the blocks (`blockResults`) and goes on.
3. `this.wait` is injected (`TASKER_WAIT`): the spec passes an instant wait and runs without timers.
4. After 20 minutes it stops following, not the run: the run goes on in the executor.

**Common mistake** — putting the polling loop in the component with `setInterval`: hard to stop, hard to test, and every page that follows a run copies it.

### Do
👀 `run-launcher.ts` and its spec, `workflow-document.store.ts`'s `run()`; build Trigger → Code (`result = {"ok": True}`) → Output on the homelab, run it, open Events.

### Check
1. A middle block fails. What does the canvas show after it?
> [!success]- Answer
> The failed block in error, and its downstream blocks as skipped or not run: the executor records a result per block, and `blockResults` maps `FAILED` to error and `SKIPPED` to skipped.
2. Why is the wait injected instead of calling `setTimeout` directly?
> [!success]- Answer
> So the spec can replace it with an instant one: the test follows a run through several states in milliseconds, without fake timers.

## 5. Tested and shipped · ~2 h

### Learn
**Definitions**
- **vitest** — the test runner (`ng test`), specs next to the code ([[Unit tests and test doubles]]).
- **Multi-stage build** — build in one image, copy the result into a small runtime image ([[Container image]]).

**Example from our projects** — `devops/docker/Dockerfile`:
```dockerfile
FROM --platform=$BUILDPLATFORM node:22-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npx ng build

FROM nginxinc/nginx-unprivileged:1.27-alpine
COPY --from=builder /app/dist/homelab-ui/browser /usr/share/nginx/html
COPY devops/docker/nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 8080
```
1. Copy `package*.json` first: the `npm ci` layer is cached until dependencies change.
2. `$BUILDPLATFORM`: build once natively; the static files are the same for every CPU.
3. The runtime image has no Node: nginx and files only, unprivileged, port 8080.

**Common mistake** — a plain `docker build` on an Apple-silicon Mac: an arm64-only image that fails on the x86 server (`exec format error`).

### Do
`make check` → prettier, `tsc`, vitest green.

**Milestone:** you can add a page and explain how data flows from the gateway to a signal to the screen.
