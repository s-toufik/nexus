---
type: concept
domain: Observability
level: intermediate
tags: [concept, observability]
updated: 2026-12-05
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
`observability/alloy/config.alloy` ([[Homelab observability]]):
- OTLP from the apps on `alloy:4317/4318` (and the Tailscale address, for tailnet devices) → `memory_limiter` → `transform` (`deployment.environment=homelab`) → `batch` → traces to Tempo, metrics to Prometheus' OTLP endpoint, logs to Loki's;
- host metrics from `/host/proc`, `/host/sys`, `/host/root` (hostPath mounts);
- cAdvisor metrics of every container, through the API server's node proxy, with its service-account token ([[RBAC]]);
- Kafka's topics and consumer groups (`prometheus.exporter.kafka`, `job="kafka"`);
- logs of every pod in `homelab` (except those annotated `homelab.io/logs: otlp`), labelled `namespace/pod/container/service_name`;
- metrics sent to Prometheus (remote write), logs to Loki.
Runs with `hostNetwork`: its UI listens on `<internal-ip>:12346` (behind Caddy on `:12345`), OTLP on the node and Tailscale addresses only. Its write-ahead log and log positions are on a 1 GiB volume.

## Check yourself
1. Why does Alloy need `hostNetwork` and hostPath mounts, and what's the risk?
> [!success]- Answer
> `hostNetwork` lets it see the server's real network interfaces and traffic; the `/proc`, `/sys` and `/` mounts let node_exporter read the host's metrics. The risk: a compromised Alloy sees the host's files and sits on the host's network. Hence it listens only on `<internal-ip>:12346`, not on every interface.
2. Follow one log line from a pod to Loki through the components.
> [!success]- Answer
> `discovery.kubernetes "pods"` lists the pods in namespace `homelab` → `discovery.relabel "pods"` drops those annotated `homelab.io/logs: otlp` and sets the labels `namespace`, `pod`, `container`, `service_name` → `loki.source.kubernetes "pods"` reads each container's log through the Kubernetes API → `loki.write "default"` pushes it to `http://loki:3100/loki/api/v1/push`, adding `host`.

3. A trace from agent-runtime reaches Tempo. Name the components it passes.
> [!success]- Answer
> `otelcol.receiver.otlp "cluster"` (gRPC `<internal-ip>:4317`) → `otelcol.processor.memory_limiter "default"` (refuses data when Alloy is short of memory) → `otelcol.processor.transform "environment"` (sets `deployment.environment` if missing) → `otelcol.processor.batch "default"` → `otelcol.exporter.otlp "tempo"` (`tempo:4317`).
4. Kafka's metrics come from Alloy, yet Kafka isn't in Prometheus' `/targets`. Where do you see whether they're collected?
> [!success]- Answer
> Alloy scrapes its own embedded exporter and pushes the result by remote write, so Prometheus never scrapes it. Look for the series instead: `up{job="kafka"}` (1 when the scrape worked) and `kafka_brokers`; or open `prometheus.exporter.kafka.default` in Alloy's UI to see its health.

## Go further
- [Alloy docs](https://grafana.com/docs/alloy/latest/), [components reference](https://grafana.com/docs/alloy/latest/reference/components/).
