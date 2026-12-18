---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Back up and restore

> Check the backups, take one now, and restore OpenBao or etcd.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. Check
1. PostgreSQL: `kubectl --context homelab -n databases get backups` → one `completed` per day.
2. OpenBao: `kubectl --context homelab -n openbao get jobs` → a `Complete` snapshot per day.
3. etcd: `ssh root@<control-plane>.<tailnet> k3s etcd-snapshot list` → a snapshot every 6 hours.

## 2. Back up now
1. PostgreSQL: `kubectl --context homelab -n databases create -f -` with a `Backup` of cluster `postgres`, method `plugin`, plugin `barman-cloud.cloudnative-pg.io` (full manifest in homelab-infra's DevOps guide).
2. OpenBao: `kubectl --context homelab -n openbao create job --from=cronjob/openbao-snapshot openbao-snapshot-manual-$(date +%s)`
3. etcd: `ssh root@<control-plane>.<tailnet> k3s etcd-snapshot save`

## 3. Restore OpenBao
1. Start a pod that copies the `openbao` bucket, then copy the snapshot to the Mac. The exact commands are in homelab-infra's DevOps guide, "Restore OpenBao".
2. Sign in with the root token: `BAO_ADDR=https://bao.<tailnet> bao login -`
3. Restore: `BAO_ADDR=https://bao.<tailnet> bao operator raft snapshot restore -force ./<snapshot>.snap`
4. Check: `BAO_ADDR=https://bao.<tailnet> bao status` → `Sealed false`.

## 4. Restore etcd
1. Stop k3s on every server, workers first: `ssh root@<server>.<tailnet> systemctl stop k3s`
2. Reset the control plane: `ssh root@<control-plane>.<tailnet> k3s server --cluster-reset --cluster-reset-restore-path=<snapshot>`
3. Start k3s on the control plane, then the workers: `ssh root@<server>.<tailnet> systemctl start k3s`
4. Check: `make status`.

## If it goes wrong
- `PostgresBackupStale` or `OpenBaoSnapshotStale` fires: read the last Job's or Backup's error; often a Garage key in OpenBao (`garage/cnpg`, `garage/openbao`).
- PostgreSQL restores aren't automated yet: [[Homelab data]], edge cases.

## Why it works
- [[Homelab data]] — what is backed up, where, how long.
- [[Backups and restores]].
