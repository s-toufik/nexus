---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-20
---

# Homelab - Use observability

> Find a metric, a log line or a trace, and see the alerts.

**Where:** `https://grafana.<tailnet>`; for admins also `https://prometheus.<tailnet>`, `https://alertmanager.<tailnet>`, `https://alloy.<tailnet>` and `https://alloy-receiver.<tailnet>` · **All guides:** [[Homelab guides]]

## 1. Logs
1. Explore, Loki: `{namespace="apps", container="<app>"}`

## 2. Traces
1. Explore, Tempo: search by service name `<app>`.

## 3. Metrics
1. Explore, Prometheus: for example `up{namespace="apps"}`.
2. Or in Prometheus itself: `https://prometheus.<tailnet>`, Status, Targets → each scrape target `UP`, or the error of the last scrape.

## 4. Alerts
1. Alerting, Alert rules → which fire and why.
2. `https://alertmanager.<tailnet>` → the alerts sent, grouped; New Silence mutes one during maintenance.

## 5. The collectors
1. `https://alloy.<tailnet>` (cluster metrics and events) or `https://alloy-receiver.<tailnet>` (the apps' OpenTelemetry) → each component of the pipeline, healthy or not, and its graph.

## If it goes wrong
- No data for an app: check that it reaches `k8s-monitoring-alloy-receiver.telemetry.svc:4317` and that `metrics.path` is set for its ServiceMonitor.

## Why it works
- [[Homelab observability]].
