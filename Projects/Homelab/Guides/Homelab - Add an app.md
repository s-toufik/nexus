---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Add an app

> Give a new app everything it needs: route, role, database, Kafka, client, secrets.

**Where:** the app's repository, then homelab-infra · **All guides:** [[Homelab guides]]

## 1. Make it deployable
1. In the app, write `devops/helm/values.yml` with only the keys it needs ([[kube-charts]]).
2. Release it, so its image and chart are on GHCR ([[Homelab - Release an app]], step 1).

## 2. Declare it
1. Add it under `apps:` in `gitops/values.yaml`:

   ```yaml
   orders-api:
     path: /api/orders
     role: app:orders
     database: true
     kafka:
       write: [orders]
     secrets: true
   ```

2. Add `gitops/releases/<chart>.yaml` with `version: <X.Y.Z>`.
3. New topic: add it under `topics:` in `gitops/local/kafka/values.yaml`.
4. Check: `make check` → passes; `.cache/render` has an Application for it.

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
