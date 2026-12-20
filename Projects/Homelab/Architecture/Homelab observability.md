---
type: architecture
project: "[[Homelab]]"
order: 7
tags: [homelab, architecture, observability]
updated: 2026-12-20
---

# Homelab observability

> Metrics in Prometheus, logs in Loki, traces in Tempo, all in Grafana on the control plane. Alloy collects logs on every node and receives OpenTelemetry from the apps. Probes call each address over the tailnet, and Alertmanager tells you when something breaks.

Previous: [[Homelab data]] · Next: [[Homelab LLM and agent]]

**Do it:** [[Homelab - Use observability]] · [[Homelab - Check the homelab]]

## Three signals, one place
```text
 every node: node-exporter ──────────────────────────────┐
 kube-state-metrics, ServiceMonitors ────────────────────┼──► Prometheus  15 days, 18 GB
 apps: OTLP gRPC :4317 / HTTP :4318 ─► Alloy receiver ───┤
                                          │ traces ──────┼──► Tempo        7 days
                                          │ logs ────────┼──► Loki        30 days
 every node: Alloy logs (pod logs) ──────────────────────┘        ▲
 Alloy singleton (cluster events) ────────────────────────────────┘
                                                   Grafana reads all three
```

- The `k8s-monitoring` chart runs [[Grafana Alloy]] in three shapes: a DaemonSet for logs, a receiver for OpenTelemetry, and a singleton for cluster-wide data.
- Every app gets `OTEL_EXPORTER_OTLP_ENDPOINT` and its service name from the app chart, so instrumented code needs no settings ([[OpenTelemetry]]).
- Everything that stores or shows data runs on the control plane. When the worker breaks, the history of how it broke survives.
- **Where to look.** Grafana for dashboards, logs and traces. For admins, Prometheus (`https://prometheus.<tailnet>`: targets, rules, raw queries), Alertmanager (`https://alertmanager.<tailnet>`: firing alerts, silences) and the two Alloy pipelines (`alloy`, `alloy-receiver`) open behind a Keycloak sign-in ([[Homelab gateway and sign-in#The platform UIs]]). Prometheus's and Alertmanager's external URLs are those addresses, so the links in an alert open there.

## Probes and alerts
The blackbox exporter calls each address: `argocd`, `grafana`, `bao`, `keycloak` and `homelab`. It goes over the tailnet, exactly as a member would. A 2xx, a redirect (301, 302, 303, 307, 308), 401 or 403 counts as an answer: a sign-in page or a redirect to `/ui/` proves the address works.

| Alert | Fires when |
|---|---|
| `EndpointDown` | an address stops answering |
| `ApplicationOutOfSync` | an Argo CD application drifts from git |
| `ApplicationUnhealthy` | an Argo CD application degrades |
| `ExternalSecretFailing` | a Secret can't be read from OpenBao |
| `OpenBaoSealed` | OpenBao is sealed |
| `GarageNodeDown` | a Garage node is unreachable |
| `PostgresBackupStale` | no PostgreSQL backup for too long |
| `OpenBaoSnapshotStale` | no OpenBao snapshot for too long |

Alertmanager sends alerts by email and to Slack, using the `alerting` secret. It also pings a heartbeat URL on a healthchecks service. If the pings stop because the whole homelab is down, the outside service tells you.

## Edge cases
- **The heartbeat is the only alert that works when everything is down.** Set `healthchecksUrl` first.
- **Probes measure the real path.** A failing probe can mean the app, the proxy, the certificate or the policy. Open the address yourself to see which.
- **Garage metrics come from the control plane's local admin port**, and they report the health of every node.
- **Backups through a plugin publish their own metric.** CloudNativePG's `cnpg_collector_last_available_backup_timestamp` stays at 0 when the barman-cloud plugin takes the backups, so `PostgresBackupStale` reads `barman_cloud_cloudnative_pg_io_last_available_backup_timestamp`.
- **The overcommit rules are off.** kube-prometheus-stack's `KubeCPUOvercommit` and `KubeMemoryOvercommit` fire when the pods would not fit after losing the biggest node. One worker runs every app by design, so they would always fire; `defaultRules.disabled` turns them off ([[Homelab decisions]]).

## Check yourself
1. Why do Prometheus, Loki and Tempo run on the control plane and not on the bigger worker?
> [!success]- Answer
> To survive the worker's failure. The worker runs the heavy and risky workloads. If observation ran there too, the outage would also take away the dashboards, logs and alerts that explain it.
2. An app emits traces but Tempo shows nothing. Where do you look?
> [!success]- Answer
> In order: the app's environment (`OTEL_EXPORTER_OTLP_ENDPOINT` points to the Alloy receiver), the receiver's logs in `telemetry`, then Tempo. The app's NetworkPolicy doesn't matter here: it controls traffic *into* the app, not out of it.
3. Why is the heartbeat an outside service rather than another Prometheus rule?
> [!success]- Answer
> A rule can't fire when Prometheus or Alertmanager is down. The heartbeat inverts the logic: silence is the alarm, and the service that notices it runs elsewhere.

4. `EndpointDown` fires for an address that opens fine in your browser. What do you check first?
> [!success]- Answer
> `probe_http_status_code` for that instance in Grafana. If the code is a working answer the probe module doesn't accept (a new redirect code, say), the rule is wrong, not the app: add the code to `valid_status_codes` in the blackbox exporter's values.

## Go further
- [Grafana k8s-monitoring chart](https://github.com/grafana/k8s-monitoring-helm)
- [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
