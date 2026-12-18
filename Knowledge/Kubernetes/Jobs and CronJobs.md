---
type: concept
domain: Kubernetes
level: beginner
tags: [concept, kubernetes]
updated: 2026-12-18
---

# Jobs and CronJobs

> A **Job** runs pods until a task completes (then stops); a **CronJob** creates a Job on a schedule.

## Why it matters
Not everything is a server. Migrations, realm sync, backups, user creation are *tasks*: run, succeed or fail, done. Jobs give them retries, logs and a status, inside the cluster, with the same Secrets and network as the services.

## How it works
- A Job's pod uses `restartPolicy: OnFailure` or `Never`; `backoffLimit` caps retries.
- `kubectl logs job/<name>` reads its output; `ttlSecondsAfterFinished` cleans it up.
- CronJob `schedule` is cron syntax (`"0 3 * * *"` = 03:00 daily), in the cluster's time zone unless `timeZone:` is set. `concurrencyPolicy` decides if runs may overlap.
- **Hooks** turn a Job into a deploy step. Argo CD's `PreSync` runs it before the sync applies anything, `PostSync` after everything is healthy; `hook-delete-policy` decides when the old Job is removed.

## In our projects
- **Migrations:** the app chart renders `migrations.command` as a `PreSync` Job, so every app's schema is migrated before its new version starts. If it fails, the sync stops and the old version keeps running ([[kube-charts]], [[Database migrations]]).
- **The realm:** `keycloak-realm` is a `PostSync` Job that imports `realm.yaml` with keycloak-config-cli once Keycloak is up ([[Homelab gateway and sign-in]]).
- **CronJobs:** the app chart's `cronJobs:`, such as Kitchen Atelier's weekly ingredient refresh and nightly product import; `openbao-snapshot`, the daily OpenBao backup at 02:30 ([[Backups and restores]]).
- Run a CronJob now: `kubectl --context homelab -n <ns> create job --from=cronjob/<name> <name>-now`.

## Pitfalls we met
- A hook Job that fails blocks the sync; read `kubectl logs job/<name>` first.
- Jobs must be **idempotent** (safe to run again): keycloak-config-cli compares the realm before it changes it; pycraftcore-migrate skips applied migrations.

## Check yourself
1. Why is the Keycloak realm import a Job and not a script you run by hand?
> [!success]- Answer
> As a hook Job it runs on every sync where the realm changed, automatically, inside the cluster with the same Secrets and network as Keycloak, and its failure shows in Argo CD with logs to read. A script you run by hand gets forgotten or run from the wrong place, and the realm drifts from the code.
2. What does "idempotent" mean, and why must every hook Job be?
> [!success]- Answer
> Running it twice gives the same result as running it once. Hooks run on every sync, and a failed one is retried, so each must check before it creates (as keycloak-config-cli does) or skip what's done (as pycraftcore-migrate does).

## Go further
- [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/), [CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/).
- [crontab.guru](https://crontab.guru/) — read cron expressions.
