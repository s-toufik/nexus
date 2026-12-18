---
type: log
date: 2026-12-18
projects: ["[[Homelab]]"]
tags: [log, homelab, postgresql, cloudnativepg, backups]
---

# 2026-12-18 PostgreSQL restore switch

## What we did
- **A restore switch in the `postgres` chart** (chart 1.1.0, homelab-infra 2.1.0, merged into develop). `restore.enabled` bootstraps the `Cluster` with `bootstrap.recovery` from the Barman Cloud plugin's ObjectStore instead of `initdb`: a named backup (`backupID`, stopping where it ends), a moment (`targetTime`), or everything archived. `backup.serverName` names the folder the cluster writes to ([[Homelab data]]).
- **Tried on the cluster.** A throwaway Cluster rendered by the chart restored the 03:00 backup: it stopped at the backup's end LSN, started timeline 2, held every database, and the roles signed in with their passwords from OpenBao. Then it was deleted; nothing was written to the bucket.
- **Docs.** homelab-infra's DevOps guide has a "Restore PostgreSQL" scenario and the README explains the switch; [[Homelab - Back up and restore]] has the steps, and the drawing [[Homelab - Restore PostgreSQL from a backup.excalidraw]] shows the flow.
- **An overview drawing.** [[Homelab - Components, data and delivery.excalidraw]]: every component on its server, what it does, the data it owns and where, what it uses, the backups to Garage, the secrets path, and how a change reaches the cluster.

## What I learned
- [[Backups and restores]]: a CloudNativePG restore is a new cluster. It must archive to an empty folder, so each restore starts a new one.
- A Cluster that already exists ignores `spec.bootstrap`, so the old one is deleted first, with `argocd.argoproj.io/skip-reconcile` on its Application so Argo CD doesn't recreate an empty one ([[GitOps and Argo CD]]).
- `backupID` alone picks the base backup but still replays every later WAL; `targetImmediate` stops at the end of that backup.
- A new Cluster has no record of the passwords it applied, so it sets every managed role's password again from its Secret ([[PostgreSQL roles and privileges]]).

## Decisions
- PostgreSQL restores in place, into a new folder ([[Homelab decisions]]).

## Next
- [x] Merge `feature/postgres-restore` into develop.
- [x] Release homelab-infra 2.1.0 (develop → main): `v2.1.0`, deployed by Argo CD.
- [ ] Rehearse [[Homelab - Back up and restore#3. Restore PostgreSQL]] once, including the Argo CD pause.
