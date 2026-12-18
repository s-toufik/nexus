---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Connect to the databases

> Open a SQL shell on a database, or reach PostgreSQL from the Mac.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. A shell in the cluster
1. List the databases: `kubectl --context homelab -n databases exec -it postgres-1 -c postgres -- psql -c '\l'`
2. Open one. Names use underscores, like `tasker_service`: `kubectl --context homelab -n databases exec -it postgres-1 -c postgres -- psql -d <database>`

## 2. From the Mac
1. Forward the primary: `kubectl --context homelab -n databases port-forward svc/postgres-rw 5432:5432`
2. Read the app's password from OpenBao: `BAO_ADDR=https://bao.<tailnet> bao kv get -mount=kv postgres/<consumer>`
3. Connect: `psql -h localhost -U <role> -d <database>`

## If it goes wrong
- `postgres-1` isn't the primary after a failover: `kubectl --context homelab -n databases get pods -l cnpg.io/instanceRole=primary`.

## Why it works
- [[Homelab data]].
