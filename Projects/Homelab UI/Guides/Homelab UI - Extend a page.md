---
type: guide
project: "[[Homelab UI]]"
tags: [guide, homelab-ui]
updated: 2026-12-18
---

# Homelab UI - Extend a page

> Call a new app's API, show a new answer detail under the agent's replies, or hide the assistant drawer on a page.

**Where:** on your Mac, in `homelab-ui` (and homelab-infra for the app's route) · **All guides:** [[Homelab UI guides]]

## Call a new API

The page calls its app on the portal's own origin, `/api/<app>/…`:

1. In homelab-infra's apps registry (`gitops/values.yaml`), the app has a `path` (`/api/<app>`) and a `role`: the portal Ingress routes the path, and the role becomes a realm role ([[Homelab - Add an app]]).
2. In homelab-ui, the feature's API service calls `HomelabApi.json()/send()` with `/api/<app>/v1/…`: it adds the access token, a timeout and the `401`/`403` handling.
3. The feature declares `access: '<role>'` and its route `canMatch: [requireAccess('<role>')]`, so only people with the role see it; the app checks the same role on every call ([[Access tokens and resource servers]]).
4. A `checkHealth: () => api.isReady('/api/<app>')` on the feature gives it a health dot, from the app's `/actuator/health/readiness`.

## Show a new answer detail

To show a new detail, add it to the agent's metadata: it appears under the arrow with a label made from its key (`cache_hit_ratio` → "Cache hit ratio"), with no change here. Only a field that should join the one-line summary needs code, in `usageSummary()`.

## Hide the assistant drawer on a page

- Add the page's path to `hiddenOn` in `provideAssistantPanel({ load, hiddenOn: ['/assistant', '/agents', …] })`, `features/agent/agent.feature.ts`.

## Why it works
- [[Homelab UI state and streaming]] — `HomelabApi`, the agent stream and its metadata.
- [[Homelab gateway and sign-in]] · [[Access tokens and resource servers]]
