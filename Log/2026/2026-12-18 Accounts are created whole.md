---
type: log
date: 2026-12-18
projects: ["[[Homelab]]"]
tags: [log, homelab, keycloak]
---

# 2026-12-18 Accounts are created whole

## What we did
- **`make user-add` in one request.** It used to create the account, then set its password in a second call. When the realm's policy refused the password, the account stayed behind without one, and the next try failed with "User exists". Now `yq` builds the account with its temporary password and `kcadm.sh create users -f -` reads it on stdin: Keycloak creates it whole or not at all ([[Homelab - Manage accounts]], drawing [[Homelab - Create an account in one step.excalidraw]]).
- **`make user-delete`** removes an account created by mistake; `make user-disable` stays for people who leave.
- **Where to sign in.** The bare Keycloak address opens the `master` realm's admin console, so homelab accounts fail there. The docs now point to `https://keycloak.<tailnet>/realms/homelab/account` and the portal ([[Homelab gateway and sign-in]], [[Homelab - Troubleshooting]]).
- Tried on the cluster with a throwaway account: a short password created nothing; a valid one created it; disable and delete worked; it is gone.

## What I learned
- [[OAuth 2.0 and OpenID Connect]]: Keycloak's admin API applies the password policy inside the create request and rolls the whole user back when it fails.

## Next
- [x] Merge `fix/user-add` into develop.
- [x] Release homelab-infra 2.1.0 (develop → main): `v2.1.0`, deployed by Argo CD.
