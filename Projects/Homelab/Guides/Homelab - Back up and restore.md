---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Back up and restore

> Check the backups, take one now, and restore PostgreSQL, OpenBao or etcd.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. Check
1. PostgreSQL: `kubectl --context homelab -n databases get backups` → one `completed` per day.
2. OpenBao: `kubectl --context homelab -n openbao get jobs` → a `Complete` snapshot per day.
3. etcd: `ssh root@<control-plane>.<tailnet> k3s etcd-snapshot list` → a snapshot every 6 hours.

## 2. Back up now
1. PostgreSQL: `kubectl --context homelab -n databases create -f -` with a `Backup` of cluster `postgres`, method `plugin`, plugin `barman-cloud.cloudnative-pg.io` (full manifest in homelab-infra's DevOps guide).
2. OpenBao: `kubectl --context homelab -n openbao create job --from=cronjob/openbao-snapshot openbao-snapshot-manual-$(date +%s)`
3. etcd: `ssh root@<control-plane>.<tailnet> k3s etcd-snapshot save`

## 3. Restore PostgreSQL
1. Pick a backup: `kubectl --context homelab -n databases get backups -o custom-columns='NAME:.metadata.name,PHASE:.status.phase,ID:.status.backupId,STOPPED:.status.stoppedAt'` → note its `ID`.
2. Note the folder the cluster writes to: `kubectl --context homelab -n databases get cluster postgres -o jsonpath='{.spec.plugins[0].parameters.serverName}'` → `<folder>`.
3. In homelab-infra, branch from the newest release: `git fetch --tags && git switch -c fix/postgres-restore "$(git tag --list 'v*' --sort=-v:refname | head -1)"`
4. In `gitops/local/postgres/values.yaml`, set `backup.serverName: <new folder>`, then `restore.enabled: true`, `restore.serverName: <folder>` and `restore.backupID: "<ID>"`. For a moment instead, `restore.targetTime: "<YYYY-MM-DDTHH:MM:SSZ>"`; for everything archived, neither.
5. Run every check:
   - `make check`
   - raw: `make lint && make render && kubeconform -strict -summary -kubernetes-version 1.37.0 -ignore-missing-schemas -schema-location default -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json' .cache/render && uv run python tools/policy.py tailscale/policy.hujson`
6. Commit and push: `git commit -am "fix(postgres): restore <ID>" && git push -u origin fix/postgres-restore`
7. Pause Argo CD for PostgreSQL: `kubectl --context homelab -n argocd annotate application postgres argocd.argoproj.io/skip-reconcile=true`
8. Delete the cluster: `kubectl --context homelab -n databases delete cluster postgres`, then `kubectl --context homelab -n databases get pvc` → no `postgres-1`.
9. Deploy the branch:
   - `make pin VERSION=fix/postgres-restore`
   - raw: `cd ansible && uv run ansible-playbook playbooks/pin.yml -e 'cluster_bootstrap_revision=fix/postgres-restore'`
10. Wait: `kubectl --context homelab -n argocd get application postgres -o jsonpath='{.spec.source.targetRevision} {.metadata.annotations.argocd\.argoproj\.io/skip-reconcile}{"\n"}'` → `fix/postgres-restore true`.
11. Resume: `kubectl --context homelab -n argocd annotate application postgres argocd.argoproj.io/skip-reconcile-`
12. Watch: `kubectl --context homelab -n databases get cluster postgres -w` → `Cluster in healthy state`.
13. Check: `kubectl --context homelab -n databases exec -it postgres-1 -c postgres -- psql -c '\l'` → every database.
14. Back up now, as in section 2.
15. Set `restore.enabled: false`, keep `backup.serverName: <new folder>`; `git commit -am "fix(postgres): end the restore" && git push`
16. Merge into develop and release ([[Homelab - Deploy a change#3. Release it]]), then follow the newest release again:
    - `make unpin`
    - raw: `cd ansible && uv run ansible-playbook playbooks/pin.yml -e 'cluster_bootstrap_revision=*'`
17. Once `<new folder>` holds 30 days of backups, delete `<folder>` with an rclone pod: homelab-infra's DevOps guide, "Restore PostgreSQL", has the pod.

## 4. Restore OpenBao
1. Start a pod that copies the `openbao` bucket, then copy the snapshot to the Mac. The exact commands are in homelab-infra's DevOps guide, "Restore OpenBao".
2. Sign in with the root token: `BAO_ADDR=https://bao.<tailnet> bao login -`
3. Restore: `BAO_ADDR=https://bao.<tailnet> bao operator raft snapshot restore -force ./<snapshot>.snap`
4. Check: `BAO_ADDR=https://bao.<tailnet> bao status` → `Sealed false`.

## 5. Restore etcd
1. Stop k3s on every server, workers first: `ssh root@<server>.<tailnet> systemctl stop k3s`
2. Reset the control plane: `ssh root@<control-plane>.<tailnet> k3s server --cluster-reset --cluster-reset-restore-path=<snapshot>`
3. Start k3s on the control plane, then the workers: `ssh root@<server>.<tailnet> systemctl start k3s`
4. Check: `make status`.

## If it goes wrong
- `PostgresBackupStale` or `OpenBaoSnapshotStale` fires: read the last Job's or Backup's error; often a Garage key in OpenBao (`garage/cnpg`, `garage/openbao`).
- The restored cluster stays in `Setting up primary`: read the recovery log, `kubectl --context homelab -n databases logs -l cnpg.io/cluster=postgres --all-containers`. `Expected empty archive` means `backup.serverName` names a folder that already holds WAL: pick a new one.
- The chart does not render: `restore.serverName` equals `backup.serverName`, or both `backupID` and `targetTime` are set.

## Why it works
- [[Homelab data]] — what is backed up, where, how long, and how a restore bootstraps the cluster.
- [[Backups and restores]].
