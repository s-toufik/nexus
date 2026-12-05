---
type: concept
domain: Observability
level: intermediate
tags: [concept, observability]
updated: 2026-12-05
---

# OpenTelemetry

> A vendor-neutral standard for telemetry: APIs and SDKs to produce traces, metrics and logs in any language, a protocol to send them (**OTLP**), and a **Collector** that receives, processes and exports them anywhere.

## Why it matters
Before OTel, each backend had its own agent and library; switching meant re-instrumenting. Now you instrument once, and decide where data goes in config. It's the industry standard — worth learning properly.

## How it works
- **SDKs** + **auto-instrumentation** (HTTP servers, clients, DB drivers) create spans and metrics.
- **Resource attributes** describe the source: `service.name`, `service.version`, `deployment.environment`.
- **Configuration by env**: `OTEL_SERVICE_NAME`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_TRACES_SAMPLER`…
- **OTLP** over gRPC (4317) or HTTP (4318).
- **Collector** pipelines: **receivers** (otlp) → **processors** (`memory_limiter`, `batch`, `resource`, filtering, sampling) → **exporters** (Tempo, Prometheus, Loki, vendors).

## In our projects
[[Grafana Alloy]] is the collector, with the OTel Collector's components inside it (`observability/alloy/config.alloy`): OTLP receivers on `alloy:4317/4318`; processors `memory_limiter` (80% of Alloy's 1 GiB), `transform` (`deployment.environment=homelab`), `batch`; exporters sending traces to Tempo, metrics to Prometheus' OTLP endpoint, logs to Loki's ([[Homelab observability]]). Apps need only the two env variables (or `OTEL_HOST`/`OTEL_PORT` for our Python services).

## Check yourself
1. Why put `memory_limiter` first in every pipeline?
> [!success]- Answer
> So the collector refuses data before it runs out of memory: when it's above its limit (80% of Alloy's memory here), it refuses new data at the door, before batching or exporting builds up more. Later in the pipeline it would be too late.
2. What changes in your app if you move from Tempo to another tracing backend?
> [!success]- Answer
> Nothing in the app: it still sends OTLP to the collector. Only the collector's exporter changes in its config.

## Go further
- [OpenTelemetry docs](https://opentelemetry.io/docs/), [Collector](https://opentelemetry.io/docs/collector/), [semantic conventions](https://opentelemetry.io/docs/specs/semconv/).
