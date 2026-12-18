---
type: concept
domain: Observability
level: intermediate
tags: [concept, observability]
updated: 2026-12-18
---

# Grafana Alloy

> A telemetry collector that runs next to your workloads: it receives what apps send (OTLP) and gathers what they don't send themselves — host metrics, container metrics, log files — wired as a graph of **components** in its own config language.

## Why it matters
Apps report their own behaviour, but the machine, the containers' resource usage and the stdout of third-party images need an agent. Alloy (successor of Grafana Agent and Promtail) does all three in one process, and embeds the [[OpenTelemetry]] Collector's components (`otelcol.*`) and many Prometheus exporters. One process can be the whole collection layer: no separate OTel Collector, no separate exporter pods.

## How it works
- Config in "Alloy syntax" (HCL-like): `component "label" { … }`, outputs wired to inputs: `forward_to = [prometheus.remote_write.default.receiver]`.
- Typical chain: `discovery.*` (find targets) → `discovery.relabel` (shape labels) → `prometheus.scrape` / `loki.source.*` → `*.write` (send).
- `prometheus.exporter.*` embed exporters: `unix` is node_exporter, `kafka` is kafka_exporter. Their metrics are scraped by a `prometheus.scrape` inside Alloy, not by Prometheus.
- `otelcol.*` are the OTel Collector's receivers, processors and exporters, wired the same way: `output { traces = [next.input] }`.
- A UI (`/graph`) shows the live component graph and each component's health.

## In our projects
Grafana's `k8s-monitoring` chart runs Alloy in three shapes, each with a preset configuration ([[Homelab observability]]):

| Collector | Shape | Runs on | Collects |
|---|---|---|---|
| `alloy-logs` | DaemonSet | every node (it tolerates the control plane's taint) | every pod's log files and the node's journal → Loki |
| `alloy-receiver` | Deployment | control plane | the apps' OTLP on 4317 (gRPC) and 4318 (HTTP) → metrics to Prometheus, traces to Tempo |
| `alloy-singleton` | one replica | control plane | cluster events → Loki |

- The apps find the receiver at `k8s-monitoring-alloy-receiver.telemetry.svc`, given by the app chart as `OTEL_EXPORTER_OTLP_ENDPOINT` ([[OpenTelemetry]]).
- Node metrics don't go through Alloy: node-exporter and kube-state-metrics, from the kube-prometheus-stack chart, are scraped by Prometheus.
- You write little Alloy syntax yourself: the chart renders it from the `features:` turned on in `gitops/values/k8s-monitoring.yaml`.

## Check yourself
1. Why is the log collector a DaemonSet and the OTLP receiver a Deployment?
> [!success]- Answer
> Logs are files on each node, so a collector must run on every node to read them. OTLP is pushed over the network to one address, so one receiver anywhere is enough, and it can sit on the control plane next to the stores.
2. Follow one log line from a pod to Loki.
> [!success]- Answer
> The container writes to standard output; the kubelet stores it in a file under `/var/log/pods` on its node. That node's `alloy-logs` pod reads the file, labels the line with its namespace, pod, container and service name, and pushes it to `loki.monitoring.svc:3100`.
3. A trace from agent-runtime reaches Tempo. Which way does it go?
> [!success]- Answer
> The OpenTelemetry SDK in agent-runtime exports it over OTLP gRPC to `k8s-monitoring-alloy-receiver.telemetry.svc:4317`. The receiver batches it and forwards it to `tempo.monitoring.svc:4317`. Tempo's metrics generator also turns its spans into RED metrics in Prometheus.

## Go further
- [Alloy docs](https://grafana.com/docs/alloy/latest/), [components reference](https://grafana.com/docs/alloy/latest/reference/components/).
