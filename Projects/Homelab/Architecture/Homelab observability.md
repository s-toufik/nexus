---
type: architecture
project: "[[Homelab]]"
order: 5
tags: [homelab, architecture, observability]
updated: 2026-12-05
---

# Homelab observability

> Three kinds of signal — metrics, logs, traces — each with its own store (Prometheus, Loki, Tempo), one collector feeding them (Alloy: your apps' OTLP, the server, every container, Kafka and every pod's logs), and Grafana showing all three linked.

Previous: [[Homelab data]] · Next: [[Homelab LLM and agent]]

**Do it:** [[Homelab - Use observability]] · [[Homelab - Check the homelab]]

Start with [[Observability]] if "metric, log, trace" isn't yet clear.

## The pipeline
```text
YOUR APPS (agent-runtime, agent-toolbox, …)
  OTLP (gRPC :4317 / HTTP :4318)
        │
        ▼
  Alloy ─┬─ OTLP: memory_limiter → transform (deployment.environment) → batch
         │    ├─ traces ──► Tempo ── span metrics, service graph ──► Prometheus
         │    ├─ metrics ─► Prometheus (/api/v1/otlp)
         │    └─ logs ────► Loki (/otlp)
         ├─ host metrics (/proc, /sys) ──────────┐
         ├─ cAdvisor: every container's CPU,     │ remote_write
         │  memory, network                      ├──────────► Prometheus
         ├─ Kafka: topics, consumer groups ──────┘
         └─ every pod's stdout logs ─────────────────────────► Loki

  Prometheus also SCRAPES pods annotated prometheus.io/scrape, and the LLM per model.
  Each source is collected once: by Alloy or by Prometheus, never both.

                    Grafana ── Prometheus · Loki · Tempo, linked by trace_id and exemplars
```

## Each piece, and why it's there
| Piece | Kind | Why |
|---|---|---|
| **[[Prometheus and PromQL\|Prometheus]]** | Metrics database | Numbers over time: CPU, request rates, `cnpg_collector_up`. 30 days / 50 GB. Receives pushes (remote write, OTLP) *and* scrapes. |
| **[[Loki and LogQL\|Loki]]** | Log database | Indexes only labels (`namespace`, `pod`, `service_name`), not the text: cheap. 30 days. |
| **[[Distributed tracing and Tempo\|Tempo]]** | Trace database | One trace = one request across services. 7 days. Also *generates* metrics from spans (rate, errors, duration per service) and a service graph. |
| **[[Grafana Alloy\|Alloy]]** | The one collector | Receives your apps' [[OpenTelemetry\|OTLP]]: batches it, protects itself (`memory_limiter`), tags it (`deployment.environment=homelab`) and fans it out, so apps don't know where data ends up. Also collects what apps don't send themselves: the server's metrics, every container's metrics, Kafka's metrics, every pod's logs. Runs with `hostNetwork` and a service account allowed to read nodes and pods. |
| **mongodb-exporter** | Exporter | Translates MongoDB's internals into Prometheus metrics. Kafka's come from Alloy's built-in exporter; PostgreSQL has one built into CloudNativePG (port 9187). |
| **llm-sd** | Tiny Python service | Tells Prometheus which LLM models are loaded right now ([[Homelab LLM and agent]]). |
| **[[Grafana]]** | UI | Dashboards (as JSON files in git), Explore, and the links between signals. |

## How a pod gets scraped
The `app` chart's `metrics: { port, path }` adds the annotations `prometheus.io/scrape: "true"`, `prometheus.io/port`, `prometheus.io/path` to the pod. Prometheus' `pods` job uses **Kubernetes service discovery**: it lists pods in `homelab`, keeps the annotated, Running ones, and rewrites the address to the annotated port. Labels `job` (from `app.kubernetes.io/name`), `namespace`, `pod` are added by relabelling. No list of targets to maintain by hand.

Discovery returns one target per container port, so a pod with five ports appears five times. After relabelling they are identical (same labels, same URL), and Prometheus keeps one scrape loop per identical target, so each pod is scraped once. Alloy does the same for pod logs: one reader per container.

## How the three signals link
- **Log → trace**: Loki's *derived field* finds `trace_id=…` in a log line and makes it a link to Tempo.
- **Trace → logs / metrics**: Tempo's data source links a span to the logs and metrics of the same service and time.
- **Metric → trace**: *exemplars* — a sample trace ID attached to a histogram bucket. On a latency spike in a graph, click the dot, open the slow trace.

That's the senior skill here: you don't search three tools, you *pivot* from symptom (metric) to example (trace) to detail (log).

## Where the data lives
| Store | Volume | Kept | What deletes old data |
|---|---|---|---|
| Prometheus | `data-data-prometheus-0`, 60 GiB | 30 days or 50 GB, whichever comes first | Prometheus itself (`--storage.tsdb.retention.time`, `.size`) |
| Loki | `data-data-loki-0`, 50 GiB | 30 days | Loki's compactor, every 10 minutes (`retention_enabled`, `retention_period: 720h`) |
| Tempo | `data-data-tempo-0`, 20 GiB | 7 days | Tempo's compactor (`block_retention: 168h`) |
| Alloy | `alloy-data`, 1 GiB | — | its write-ahead log and where it stopped reading each pod's log |

Every store is on a persistent volume, so a restart loses nothing; `emptyDir` is only `/tmp` scratch space. The volumes are folders on the server's disk (k3s's local-path), which doesn't enforce their size: time is the real limit, and Prometheus also has a size limit. `make verify` checks that each retention actually runs.

## Instrumenting a new app
Set two variables and the app's telemetry appears:
```yaml
env:
  OTEL_SERVICE_NAME: myapi
  OTEL_EXPORTER_OTLP_ENDPOINT: http://alloy:4318
```
Its stdout logs are collected anyway by Alloy. Pods annotated `homelab.io/logs: otlp` are skipped by Alloy, because they already send logs through OTLP — otherwise every line would be stored twice. The chart gives this annotation to the release's Jobs and CronJobs too.

An app behind a [[NetworkPolicy]] needs an egress rule to Alloy. Alloy is on the host network, so the rule names the node address, not a pod: `ipBlock: { cidr: 10.250.0.1/32 }` on ports 4317 and 4318.

## Edge cases
- **Out-of-order samples**: pushes can arrive late; Prometheus accepts samples up to 30 min old (`out_of_order_time_window`).
- **Scraping keeps a model awake**: llama-swap unloads a model after `ttl` seconds idle, but a scrape counts as activity. llm-sd lists an on-demand model only during its first `ttl` seconds, and always-on models all the time. A monitoring system that changes what it monitors — a classic trap.
- **High cardinality kills Prometheus**: a label with unbounded values (user ID, request ID) creates a new time series per value. Put those in logs or traces, never in metric labels.
- **Alloy listens only where it must**: its UI on the node address `10.250.0.1:12346`, OTLP on the node address and the Tailscale address. With `hostNetwork`, listening on every address would put it on the LAN.
- **Kafka not up when Alloy starts** (after a reboot): the Kafka exporter can't connect and stays unhealthy; Alloy's `/-/healthy` answers 500 and the liveness probe restarts Alloy until it can.
- **A target is down** in `make targets`: usually the pod's `metrics.port` isn't the port its metrics are on.

## Check yourself
1. Your API is slow since 10:00. Which signal do you open first, and how do you get to a log line of one slow request?
> [!success]- Answer
> Metrics first: the API's latency panel shows when and how much. Click an exemplar on the spike to open a slow request's trace in Tempo; from a span, follow the link to Loki's logs for that service and time (or the trace's `trace_id`), and read the line.
2. Why does Loki index labels but not the log text? What does that cost you when searching?
> [!success]- Answer
> Indexing only a few labels keeps the index small and storage cheap. The cost: searching text means scanning every line of the streams you selected, so a search is fast only once labels and a short time range narrow it down.
3. Why do apps send to Alloy instead of straight to Tempo/Prometheus/Loki?
> [!success]- Answer
> They speak one protocol to one address. Alloy batches, protects itself with `memory_limiter`, adds `deployment.environment=homelab` and fans out to the three stores. Changing a backend, or adding one, is an Alloy config change; no app is touched.
4. You add `user_id` as a label on a request counter. What happens after a month?
> [!success]- Answer
> Every user creates new series, multiplied by the other labels' values, and they're kept for 30 days. After a month Prometheus holds far more series: memory and disk grow, queries slow down, and it can run out of memory. Put `user_id` in logs or traces instead.
5. agent-toolbox's NetworkPolicy allows `podSelector: alloy` on 4318, yet its traces never arrive. Why?
> [!success]- Answer
> Alloy runs on the host network: its pod's address is the node's, and a pod selector doesn't match traffic to a host-network pod. The rule has to name the node address (`ipBlock 10.250.0.1/32`) on 4317 and 4318.

## Go further
- [OpenTelemetry: observability primer](https://opentelemetry.io/docs/concepts/observability-primer/).
- [Google SRE book: monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/) — the four golden signals.
- [Prometheus: configuration, kubernetes_sd_config](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#kubernetes_sd_config).
- [Grafana: exemplars](https://grafana.com/docs/grafana/latest/fundamentals/exemplars/).
