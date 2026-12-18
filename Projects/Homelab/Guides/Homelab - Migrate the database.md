---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Migrate the database

> Run, follow and recover an app's schema migrations.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. How they run
1. A migration runs as the app's `<app>-migrations` Job before each sync. Nothing to start by hand: deploy the app ([[Homelab - Release an app]]).

## 2. Follow one
1. Watch it: `kubectl --context homelab -n apps get jobs | grep migrations`
2. Read its log: `kubectl --context homelab -n apps logs job/<app>-migrations`

## 3. When one fails
1. The sync stops and the old version keeps running. Read the log, fix the migration in the app, release a new version.
2. To run it again without a new version, sync the app again: `kubectl --context homelab -n argocd annotate application <app> argocd.argoproj.io/refresh=hard --overwrite`

## If it goes wrong
- `CreateContainerConfigError` on the Job: the app's Secrets aren't there yet. See [[Homelab - Manage secrets]].

## Why it works
- [[Homelab data]] — why migrations run first.
- [[Database migrations]].
