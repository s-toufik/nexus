---
type: log
date: 2026-12-05
projects: ["[[Homelab]]", "[[Homelab UI]]", "[[kube-charts]]"]
tags: [log, observability, alloy]
---

# 2026-12-05 Alloy takes over OTLP and Kafka metrics

## What we did
- **One collector.** [[Grafana Alloy|Alloy]] receives the apps' OTLP and collects Kafka's metrics; the OTel Collector and kafka-exporter releases are removed from homelab-infra, the gateway (`:9308`), `make validate` and the Postman collection.
- Alloy's OTLP chain: `otelcol.receiver.otlp` (node address and Tailscale address) → `memory_limiter` (80%) → `transform` (`deployment.environment`) → `batch` → Tempo, Prometheus (`/api/v1/otlp`), Loki (`/otlp`). Kafka: `prometheus.exporter.kafka` → `job="kafka"` → remote write.
- **The apps point at Alloy.** agent-runtime, every agent, agent-toolbox and kitchen-atelier (its CronJobs too) set `OTEL_HOST: alloy`. Their NetworkPolicies reach it with `ipBlock <internal-ip>/32` on 4317/4318.
- **Each source scraped once.** The LLM's static Prometheus target went: llm-sd already lists every model. `make verify` now fails if an endpoint is scraped twice or a Kafka series is duplicated.
- **Storage and retention.** Every store is on a persistent volume; `make verify` checks the volumes are bound, Prometheus' limits and oldest sample, Loki's last compactor run and Tempo's retention errors.
- **kube-charts 0.3.1** copies `podAnnotations` to Jobs and CronJobs, so `homelab.io/logs: otlp` reaches them.
- **homelab-ui** no longer lists the two removed services; the map shows Alloy receiving OTLP and reading Kafka.
- Notes updated: [[Homelab observability]], [[Grafana Alloy]], [[OpenTelemetry]], the paths and the Homelab canvas.

## What I learned
- A NetworkPolicy's `podSelector` doesn't match a pod on the host network: its address is the node's. Egress to Alloy has to be an `ipBlock` ([[NetworkPolicy]], [[hostPort and hostNetwork]]).
- Prometheus keeps one scrape loop per identical target (same labels, same URL), so a pod discovered once per port is still scraped once. Two *jobs* pointing at the same endpoint are not deduplicated.
- Helmfile doesn't uninstall a release removed from the file; `helm uninstall` it, or start from an empty namespace.
- Alloy's `/-/healthy` answers 500 while a component is unhealthy, so a liveness probe on it restarts Alloy until Kafka is up.

## Decisions
- [[Homelab decisions]]: Alloy is the one collector; scheduled jobs stay CronJobs.

## Next
- [x] Publish kube-charts 0.3.1, tag the apps, bump `versions.yaml`.
- [ ] Reset and redeploy the homelab.
- [ ] Recapture the homelab-ui screenshots that show the old services (Status, Metrics targets, Pipeline, Control center, Map).
- [ ] After a week, read `make verify`'s storage section: is the oldest sample about 7 days old for Tempo and growing for the others?
