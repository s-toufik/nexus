---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Stop, start and scale

> Take a server down for maintenance and bring it back, or change how many copies of an app run.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. Maintenance on the worker
1. Move its pods off: `kubectl --context homelab drain <worker> --ignore-daemonsets --delete-emptydir-data`
2. Do the work, or shut it down: `ssh root@<worker>.<tailnet> systemctl poweroff`
3. Once it is back: `kubectl --context homelab uncordon <worker>`

## 2. Restart an app
1. `kubectl --context homelab -n apps rollout restart deployment <app>`

## 3. Scale an app
1. Set `replicas` in the app's `values:` under `apps:` in `gitops/values.yaml`, then release ([[Homelab - Deploy a change]]). A `kubectl scale` is undone by Argo CD.

## If it goes wrong
- Pods stay `Pending` after a drain: they need the worker, which is the only node that takes them. That is expected until it is back.

## Why it works
- [[Homelab cluster and network]] — placement.
