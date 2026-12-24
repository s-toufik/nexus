---
type: architecture
project: "[[Homelab]]"
order: 6
tags: [homelab, architecture, data]
updated: 2026-12-24
---

# Homelab data

> PostgreSQL for everything relational, run by CloudNativePG with one database and one role per consumer; Kafka for events, run by Strimzi with one SCRAM user per app. Backups go to Garage, so every one exists on both servers.

Previous: [[Homelab gateway and sign-in]] · Next: [[Homelab observability]]

**Do it:** [[Homelab - Connect to the databases]] · [[Homelab - Migrate the database]] · [[Homelab - Use Kafka]] · [[Homelab - Back up and restore]]

## PostgreSQL
The CloudNativePG [[Operator]] runs one `Cluster`, `postgres`, on the worker: one instance, 20 GB.

| Service | Points to |
|---|---|
| `postgres-rw.databases.svc` | the primary: every app reads and writes here |
| `postgres-ro`, `postgres-r` | replicas or any instance: unused with one instance |

**One database and one role per consumer.** The `postgres` chart reads the apps registry. Every app with `database: true` gets a database and an owner role with the app's name, written with underscores: `tasker_service`. The chart also declares the platform's own databases in its `databases:` list — Keycloak's, and Open WebUI's `open_webui` in the namespace `chat` with the extension `vector` (CloudNativePG creates a listed extension, so the app never needs to be superuser), and the read-only role `mcp`, which the PostgreSQL MCP server uses with `pg_read_all_data` and `pg_monitor` ([[PostgreSQL roles and privileges]]).

**Passwords never leave the platform.** The chart generates each password and pushes it to OpenBao `postgres/<consumer>`. External Secrets writes it twice: `role-<consumer>` in `databases` for the operator, and `<app>-postgres` in `apps` for the app ([[Homelab secrets]]).

**Migrations run before the new version.** Each app's chart has a `PreSync` Job that runs the app's migrations ([[Database migrations]]). If it fails, Argo CD stops the sync and the old version keeps running.

## Kafka
Strimzi runs `kafka`: one combined controller and broker node (`kafka-combined-0`), KRaft, 10 GB ([[Kafka]]).

| Piece | Where it is declared |
|---|---|
| topics | the `kafka` chart's values, for example `notifications` (3 partitions, 7 days) and `notifications.dlq` (30 days) |
| users | the apps registry: `kafka.write`, `kafka.read`, `kafka.groups` become a KafkaUser with exactly those ACLs; `users:` in the chart's values declares the others, like `kafka-ui` (describe the cluster, read every topic, describe every group) |
| passwords | generated, pushed to `kafka/<app>`, read into `<app>-kafka` |

Clients connect to `kafka-kafka-bootstrap.kafka.svc:9092` with SCRAM-SHA-512. To look at topics, messages and consumer lag, admins open Kafka UI at `https://kafka-ui.<tailnet>`, read only ([[Homelab gateway and sign-in#The platform UIs]]).

## Backups
| Data | Method | Bucket | When | Kept |
|---|---|---|---|---|
| PostgreSQL | Barman Cloud plugin: continuous WAL, base backup | `postgres` | daily 03:00 | 30 days |
| OpenBao | Raft snapshot, uploaded with rclone | `openbao` | daily 02:30 | 30 days |
| etcd | k3s snapshot | `etcd` | every 6 hours | 28 |

Kafka is not backed up: its topics carry events between services, and the services keep the record in PostgreSQL. Garage keeps each bucket on both servers ([[Homelab servers]], [[Backups and restores]]).

## Edge cases
- **A restore is a values change.** CloudNativePG restores by bootstrapping a `Cluster` from the bucket. With `restore.enabled`, the `postgres` chart renders `bootstrap.recovery` from the folder `restore.serverName`: exactly the backup `restore.backupID`, the moment `restore.targetTime`, or everything archived. A Cluster that already exists ignores its bootstrap, so the old one is deleted first, with Argo CD paused for it ([[Homelab - Back up and restore#3. Restore PostgreSQL]], drawing [[Homelab - Restore PostgreSQL from a backup.excalidraw]]).
- **Restore into a fresh folder.** The cluster writes to the folder `backup.serverName`. A restored one needs a new folder, or CloudNativePG refuses to archive over the WAL it came from; the chart refuses to render the same name twice. Retention no longer prunes the old folder, so it is deleted by hand after 30 days.
- **Passwords survive a restore.** The new Cluster sets every role's password from its `role-<consumer>` Secret, so the roles keep the passwords in OpenBao, even ones rotated after the backup. The Cluster's name, `postgres-rw` and the apps' Secrets don't change.
- **One moment for every database.** A restore brings every database back to the same point, Keycloak's included.
- **PostgreSQL needs signals.** It stops its own processes with signals. On Ubuntu 26.04 that needs k3s v1.37.4 or newer ([[AppArmor]]).
- **One instance means downtime on a node reboot.** The worker's nightly window is the database's maintenance window.

## Check yourself
1. Why does every app get its own role instead of sharing one?
> [!success]- Answer
> Least privilege and blast radius: a leaked password or a bad query in one app touches only that app's database. It also keeps audit logs and connection counts per app, and a password can be rotated without touching the others.
2. Why is a failed migration harmless to the running app?
> [!success]- Answer
> It runs as a `PreSync` hook, before Argo CD changes anything else. When the hook fails, the sync stops: the old Deployment, with its old pods, stays in place. Migrations should still be backward-compatible, so the old version can run on the new schema if the rollout itself fails later.
3. The worker's disk dies. What can you recover, and from where?
> [!success]- Answer
> PostgreSQL from the base backup and WAL in Garage, which the control plane's Garage also holds. OpenBao and etcd live on the control plane anyway. Kafka's undelivered events are lost, which the design accepts.

## Go further
- [CloudNativePG: backup and recovery](https://cloudnative-pg.io/documentation/current/backup_recovery/)
- [Barman Cloud plugin](https://cloudnative-pg.io/plugin-barman-cloud/)
- [Strimzi: KafkaUser](https://strimzi.io/docs/operators/latest/deploying#assembly-using-the-user-operator-str)
