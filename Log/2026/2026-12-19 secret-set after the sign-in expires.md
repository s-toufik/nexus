---
type: log
date: 2026-12-19
projects: ["[[Homelab]]"]
tags: [log, homelab, openbao]
---

# 2026-12-19 secret-set after the sign-in expires

## What we did
- **A 403 that meant "sign in again".** `make secret-set` failed with `403 permission denied` an hour and a half after `make login`. The OpenBao sign-in lasts 1 hour, and OpenBao answers an expired token with a plain 403, even for `bao token lookup`.
- **`make secret-set` and `make secret-rotate` check the sign-in first** and stop with "sign in to OpenBao first: make login" before asking any value ([[Homelab - Manage secrets]], drawing [[Homelab - secret-set after the sign-in expires.excalidraw]]).
- **`make secret-set` never replaces a secret.** It used to hide `kv get`'s error and fall back to `kv put`, which replaces the whole secret: a failed read with a valid token would have dropped the keys not given. Now `kv put -cas=0` creates a new path only, and `kv patch` changes an existing one.
- Tried on a throwaway path: signed out, both targets stop at once; signed in, a new path is created, a second run changes only its key, rotate changes only its key; the path is deleted.

## What I learned
- [[OpenBao and External Secrets]]: KV v2's check-and-set `cas=0` writes only when the key doesn't exist yet, so "create or patch" needs no read first.

## Next
- [x] Merge `fix/secret-set` into develop.
- [x] Released with homelab-infra 2.2.0 (develop → main).
