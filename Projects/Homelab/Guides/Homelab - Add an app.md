---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-24
---

# Homelab - Add an app

> Give a new app everything it needs: route, role, database, Kafka, client, secrets, and its place on the portal's Map and Platform.

**Where:** the app's repository, then homelab-infra · **All guides:** [[Homelab guides]]

## 1. Make it deployable
1. In the app, write `devops/helm/values.yml` with only the keys it needs ([[kube-charts]]).
2. Release it, so its image and chart are on GHCR ([[Homelab - Release an app]], step 1).

## 2. Declare it
1. Add it under `apps:` in `gitops/values.yaml`:

   ```yaml
   orders-api:
     description: Takes and tracks orders
     path: /api/orders
     role: app:orders
     database: true
     kafka:
       write: [orders]
     calls: [notification-service]
     secrets: true
   ```

2. Add `gitops/releases/<chart>.yaml` with `version: <X.Y.Z>`.
3. New topic: add it under `topics:` in `gitops/local/kafka/values.yaml`.
4. Check: `make check` → passes; `.cache/render` has an Application for it.

## Put it on the portal
1. Map: `description` and `calls` above draw its box and arrows; set `kind: ui`, `agent` or `tool` when it is not an `app`. Add `map.<app>.links` for what it reaches that no field says (an outside service under `map.outside`, a component's node). Its role, database, topics, secrets and telemetry add their arrows by themselves.
2. Platform, for an app with a UI: add a card to `PORTAL_LINKS` under `apps.homelab-ui.values.env`:

   ```json
   {"label": "Orders", "group": "Apps", "url": "https://homelab.{{ .site.tailnet }}/orders/", "description": "Take and track orders", "issues": "{{ include "homelab.github" . }}/orders-api/issues"}
   ```

3. Check: `make check` → passes; in `.cache/render`, homelab-ui's `PORTAL_MAP` has a node `orders-api`.

## 3. Ship it
1. Release the change ([[Homelab - Deploy a change]]).
2. If it has `secrets:`, store them: `make secret-set SECRET=apps/<name> KEYS="…"`
3. Check: `kubectl --context homelab -n argocd get application <app>` → `Synced`, `Healthy`; `https://homelab.<tailnet><path>` answers.

## If it goes wrong
- `CreateContainerConfigError`: a Secret it reads is missing. See [[Homelab - Manage secrets]].

## Why it works
- [[Homelab deployment]] — the apps registry.
- [[Homelab gateway and sign-in]] — routes and roles.
- [[Homelab data]] — databases and Kafka users.
- [[Homelab UI page - Map]], [[Homelab UI page - Platform]] — what the portal draws from the registry.
