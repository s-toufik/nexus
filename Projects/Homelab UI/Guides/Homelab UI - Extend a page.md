---
type: guide
project: "[[Homelab UI]]"
tags: [guide, homelab-ui]
updated: 2026-12-24
---

# Homelab UI - Extend a page

> Call a new app's API, add a card to Platform, or add an arrow to the Map.

**Where:** on your Mac, in `homelab-ui` and homelab-infra · **All guides:** [[Homelab UI guides]]

## Call a new API
1. In homelab-infra's apps registry (`gitops/values.yaml`), give the app a `path` (`/api/<app>`) and a `role` ([[Homelab - Add an app]]).
2. In homelab-ui, the feature's API service calls `HomelabApi.json()/send()` with `/api/<app>/v1/…`.
3. Put the route behind `canMatch: [requireAccess('<role>')]`.
4. Check: the page answers with the role, and "You don't have access to this" without it.

## Add a card to Platform
1. In homelab-infra, add a link to `PORTAL_LINKS` under `apps.homelab-ui.values.env`, with `label`, `group`, an `https` `url`, `description`, and `issues` (`{{ include "homelab.github" . }}/<repo>/issues`); `adminOnly: true` for admins only.
2. Run: `make check` → passes.
3. Release homelab-infra ([[Homelab - Deploy a change]]).
4. Check: reload `/platform` → the card, with no homelab-ui release.

## Add an arrow to the Map
1. Between two apps: add the callee to the caller's `calls` in the registry.
2. To something that is not an app: add a node to `serviceMap.nodes` and the arrow to `serviceMap.edges`.
3. Run: `make check` → passes.
4. Release homelab-infra; check: reload `/map` → the arrow.

## Why it works
- [[Homelab UI state and streaming]] — `HomelabApi` and the stores.
- [[Homelab UI page - Platform]], [[Homelab UI page - Map]] — what the files hold.
- [[Homelab gateway and sign-in]] · [[Access tokens and resource servers]]
