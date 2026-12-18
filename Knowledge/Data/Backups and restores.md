---
type: concept
domain: Data
level: beginner
tags: [concept, data, operations]
updated: 2026-12-18
---

# Backups and restores

> A copy of your data from which you can rebuild — *tested* by restoring it. The **3-2-1 rule**: 3 copies, on 2 kinds of media, 1 off-site.

## Why it matters
Disks die, commands are mistyped, software corrupts data, ransomware encrypts it. The only question that matters is: how much can you lose (**RPO**), and how long to get back (**RTO**)?

## How it works
- **Logical** backups (`pg_dump`): portable, per database, consistent snapshot; slower for big data.
- **Physical** backups (file copies, base backup + WAL archiving): fast, point-in-time recovery possible; tied to version.
- **Point-in-time recovery**: base backup + the write-ahead log replayed to any moment.
- **Retention**: keep N days/weeks/months.
- **Atomic writes**: write to `.tmp`, rename when complete — a half-written file never looks finished.
- **Test restores** regularly, ideally automated.

## In our projects
- **PostgreSQL**: CloudNativePG's Barman Cloud plugin archives the WAL continuously and takes a base backup every day at 03:00, into the `postgres` bucket of [[Object storage and Garage|Garage]], kept 30 days ([[Homelab data]]).
- **OpenBao**: a Raft snapshot every day at 02:30, bucket `openbao`, 30 days. **etcd**: a k3s snapshot every 6 hours, bucket `etcd`, 28 kept.
- Garage runs on both servers with a replication factor of 2, so every backup sits on two disks in two machines.
- `PostgresBackupStale` and `OpenBaoSnapshotStale` fire when a backup is overdue ([[Homelab observability]]).
- RPO: minutes for PostgreSQL (the WAL), up to 24 h for OpenBao, up to 6 h for etcd. Steps: [[Homelab - Back up and restore]].

## Pitfalls we met
- **Both copies are at home.** Two servers, two disks, one place: that's 3-2-**0**. A fire or a theft takes both. The next step is a copy off-site.
- **A restore is a new cluster.** CloudNativePG restores by bootstrapping a `Cluster` from the bucket. The `postgres` chart's `restore` values render it: a named backup, a point in time, or everything archived ([[Homelab data]]).
- A restore replaces data: do it into a scratch database first when unsure.

## Check yourself
1. What's our RPO for PostgreSQL today, and what limits the RTO?
> [!success]- Answer
> RPO: minutes, because the WAL is archived to Garage continuously, on top of the daily base backup. The RTO is limited by the restore itself: a new CloudNativePG cluster bootstrapped from the bucket, as fast as the base backup downloads and the WAL replays. Rehearsing [[Homelab - Back up and restore#3. Restore PostgreSQL]] keeps it short.
2. Why `custom` format for `pg_dump`?
> [!success]- Answer
> It's compressed, and `pg_restore` can read it selectively: one table or schema, in any order, in parallel jobs. A plain SQL dump can only be replayed whole.

## Go further
- [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html), [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html), [continuous archiving and PITR](https://www.postgresql.org/docs/current/continuous-archiving.html).
- [CloudNativePG: backup and recovery](https://cloudnative-pg.io/documentation/current/backup_recovery/).
- [The 3-2-1 backup strategy](https://www.backblaze.com/blog/the-3-2-1-backup-strategy/).
