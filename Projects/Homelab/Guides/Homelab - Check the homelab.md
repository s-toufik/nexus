---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-20
---

# Homelab - Check the homelab

> See at a glance whether everything is running, and where it isn't.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. The overview
1. Nodes and applications:
   - `make status`
   - raw: `kubectl --context homelab get nodes && kubectl --context homelab -n argocd get applications -o custom-columns='NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status,REVISION:.status.sync.revision'`
   - → both nodes `Ready`; every application `Synced` and `Healthy`.
2. The deployed version of every application:
   - `make show-versions`
   - raw: `kubectl --context homelab -n argocd get applications -o json | uv run python tools/versions.py`
   - → each app's chart version, the homelab-infra tag of each component, their sync, health and images.

## 2. What isn't right
1. Pods not running: `kubectl --context homelab get pods -A | grep -vE 'Running|Completed'` → nothing.
2. Secrets not read: `kubectl --context homelab get externalsecrets -A | grep -v SecretSynced` → nothing.
3. Alerts: `https://grafana.<tailnet>`, Alerting, Alert rules, or `https://alertmanager.<tailnet>` → none firing.
4. Backups: `kubectl --context homelab -n databases get backups` → one `completed` per day.

## 3. What a service logged
1. Follow it, from its last 200 lines; `Ctrl-C` stops:
   - `make logs APP=<name>`, for example `notification-service`, `keycloak` or the pod `postgres-1`
   - raw: `kubectl --context homelab get deployments,statefulsets,daemonsets,pods -A --field-selector metadata.name=<name>`, then `kubectl --context homelab -n <namespace> logs <kind>/<name> --all-containers --prefix --tail=200 -f`
2. Its previous run, after a restart: `kubectl --context homelab -n <namespace> logs <pod> --all-containers --previous`

## If it goes wrong
- [[Homelab - Troubleshooting]].

## Why it works
- [[Homelab observability]] — the probes and alerts.
- [[Homelab failure modes]].
