---
type: concept
domain: Observability
level: beginner
tags: [concept, observability]
updated: 2026-12-18
---

# Grafana

> The UI for observability: **data sources** (Prometheus, Loki, Tempo…), **dashboards** of panels built from queries, **Explore** for ad-hoc investigation, and links between signals.

## Why it matters
Data you can't see is useless. Grafana is the common window in most companies; knowing how to build a dashboard, read a panel's query, and pivot from a metric to logs and traces is daily operational work.

## How it works
- **Provisioning**: data sources and dashboards from files at start-up — configuration as code.
- **Dashboards** are JSON; **variables** (`$service`) make them reusable.
- **Explore**: query any source, split view, jump from logs to traces.
- **Correlations**: Loki derived fields (log → trace), Tempo `tracesToLogs`/`tracesToMetrics`, Prometheus exemplars.
- Auth: its own users, or **OAuth/OIDC** with role mapping.
- Service accounts and tokens for API access.

## In our projects
- Grafana comes with the kube-prometheus-stack chart, on the control plane, at `https://grafana.<tailnet>` ([[Homelab observability]]).
- Data sources are provisioned and linked: Prometheus, Loki (a `trace_id` label links to Tempo) and Tempo (traces link to their logs, and a service map from Prometheus).
- Dashboards come from ConfigMaps labelled `grafana_dashboard`, found by Grafana's sidecar in every namespace: the chart's own dashboards for the cluster and nodes, and any a chart adds.
- Signs in with Keycloak (its own OIDC client): `homelab-admins` become Admin, everyone else Viewer.
- `grafana-mcp` uses a service-account token with the Viewer role, stored at `mcp/grafana` in OpenBao, for the agents' `grafana_*` tools.
- To keep a dashboard: export its JSON from Grafana into a ConfigMap with the `grafana_dashboard` label in a chart, then release.

## Check yourself
1. Why provision dashboards from git instead of saving them in Grafana's database?
> [!success]- Answer
> Git keeps them versioned, reviewed and reproducible: a rebuilt Grafana gets them back, a change can be undone, and what runs matches the repository. Saved only in its database, a dashboard is lost with the volume and changes without a trace.
2. From a latency panel, how do you reach the slow request's logs?
> [!success]- Answer
> Through an exemplar: click a point on the panel, which links to an example trace in Tempo. From the trace, `tracesToLogs` opens Loki filtered on that trace's service and time (and `trace_id`).

## Go further
- [Grafana docs](https://grafana.com/docs/grafana/latest/), [provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/), [exemplars](https://grafana.com/docs/grafana/latest/fundamentals/exemplars/).
