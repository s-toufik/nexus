---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Use observability

> Find a metric, a log line or a trace, and see the alerts.

**Where:** `https://grafana.<tailnet>` · **All guides:** [[Homelab guides]]

## 1. Logs
1. Explore, Loki: `{namespace="apps", app_kubernetes_io_name="<app>"}`

## 2. Traces
1. Explore, Tempo: search by service name `<app>`.

## 3. Metrics
1. Explore, Prometheus: for example `up{namespace="apps"}`.

## 4. Alerts
1. Alerting, Alert rules → which fire and why.

## If it goes wrong
- No data for an app: check that it reaches `k8s-monitoring-alloy-receiver.telemetry.svc:4317` and that `metrics.path` is set for its ServiceMonitor.

## Why it works
- [[Homelab observability]].
