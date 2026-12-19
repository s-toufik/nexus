---
type: log
date: 2026-12-19
projects: ["[[Homelab]]"]
tags: [log, homelab, observability]
---

# 2026-12-19 Alerts that fire while everything works

## What we did
- **The alerts reached Slack.** Storing the `alerting` secret gave Alertmanager its config, and it sent everything that was firing. The application and secret alerts resolved once the other secrets were stored; `notification-service` ran its migration and turned Healthy.
- **Three alerts kept firing while their targets worked**, each because of its rule (drawing [[Homelab - Alerts that fire while everything works.excalidraw]]):
  - `EndpointDown` for OpenBao: it answers `/` with `307` to `/ui/`, which the probe module didn't accept. 307 and 308 now count as answers.
  - `PostgresBackupStale`: the rule read CloudNativePG's own backup metric, which stays at 0 when the barman-cloud plugin takes the backups. It reads the plugin's metric now.
  - `KubeMemoryOvercommit`: it asks whether the pods fit after losing the biggest node, which one worker never can. It and `KubeCPUOvercommit` are off ([[Homelab decisions]]).
- [[Homelab observability]] and the README describe what counts as an answer and which metric the backup rule reads.

## What I learned
- [[Prometheus and PromQL]]: when an alert fires and the service works, read the series behind the rule (`probe_http_status_code`, the backup timestamp) before touching the service.

## Next
- [x] Merge `fix/alerts` into develop.
- [x] Release homelab-infra 2.1.1 (develop → main): `v2.1.1`, deployed; Prometheus fires only `Watchdog`.
