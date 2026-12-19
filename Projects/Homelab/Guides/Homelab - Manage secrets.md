---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Manage secrets

> Store, rotate and read secrets in OpenBao.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. Sign in
1. Run:
   - `make login`
   - raw: `BAO_ADDR=https://bao.<tailnet> bao login -method=oidc`

## 2. Store values
1. Each value is asked for without echo:
   - `make secret-set SECRET=<path> KEYS="<key> <key>"`
   - raw: `export BAO_ADDR=https://bao.<tailnet>; bao token lookup >/dev/null; pairs=(); for key in <key> <key>; do read -rsp "$key: " value; echo; pairs+=("$key=$value"); done; bao kv put -mount=kv -cas=0 <path> "${pairs[@]}" 2>/dev/null || bao kv patch -mount=kv <path> "${pairs[@]}"`
   - A new path is created; on an existing one only the keys you give change, the others stay.

## 3. Rotate a generated password
1. Give it a new value, for example `postgres/<consumer>` or `kafka/<app>`:
   - `make secret-rotate SECRET=<path>`
   - raw: `BAO_ADDR=https://bao.<tailnet> bao kv patch -mount=kv <path> password="$(openssl rand -base64 48 | tr -dc 'A-Za-z0-9' | head -c 40)"`
2. Find the ExternalSecrets that read it: `kubectl --context homelab get externalsecrets -A | grep <name>`
3. Sync them now: `kubectl --context homelab -n <namespace> annotate externalsecret <name> force-sync=$(date +%s) --overwrite`

## 4. Read a value
1. `BAO_ADDR=https://bao.<tailnet> bao kv get -mount=kv <path>`

## If it goes wrong
- `sign in to OpenBao first`, or `permission denied` from a raw `bao` command: your sign-in expired after 1 hour; `make login` again. `make secret-set` checks this before asking any value.
- The pod doesn't see the new value: check that the ExternalSecret synced, then that Reloader restarted the pod.

## Why it works
- [[Homelab secrets]] — paths, policies, the push-once rule.
