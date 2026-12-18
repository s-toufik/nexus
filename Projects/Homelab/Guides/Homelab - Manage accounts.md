---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Manage accounts

> Create, disable and delete Keycloak accounts.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. Create an account
1. `GROUP` is `homelab-users` or `homelab-admins`; the first password needs 12 characters or more:
   - `make user-add USER=<name> GROUP=homelab-users`
   - raw: `read -rsp "first password for <name>: " password; echo`, then `PASSWORD="$password" NAME=<name> GROUP=homelab-users yq -n -o=json '{"username": strenv(NAME), "enabled": true, "groups": [strenv(GROUP)], "requiredActions": ["UPDATE_PASSWORD", "CONFIGURE_TOTP"], "credentials": [{"type": "password", "value": strenv(PASSWORD), "temporary": true}]}' | kubectl --context homelab -n identity exec -i deploy/keycloak -- sh -ec 'kc=/opt/keycloak/bin/kcadm.sh; $kc config credentials --server http://localhost:8080 --realm master --user "$KC_BOOTSTRAP_ADMIN_USERNAME" --password "$KC_BOOTSTRAP_ADMIN_PASSWORD"; $kc create users -r homelab -f -'`
   → `Created new user with id '<id>'`.
2. Give the person the temporary password. At first sign-in on `https://homelab.<tailnet>` or `https://keycloak.<tailnet>/realms/homelab/account`, they set their own password and TOTP.

## 2. Disable an account
1. Run:
   - `make user-disable USER=<name>`
   - raw: `kubectl --context homelab -n identity exec deploy/keycloak -- sh -ec 'kc=/opt/keycloak/bin/kcadm.sh; $kc config credentials --server http://localhost:8080 --realm master --user "$KC_BOOTSTRAP_ADMIN_USERNAME" --password "$KC_BOOTSTRAP_ADMIN_PASSWORD"; id=$($kc get users -r homelab -q exact=true -q username=<name> --fields id --format csv --noquotes); $kc update users/$id -r homelab -s enabled=false'`
2. Remove their devices in the Tailscale admin console if they leave.

## 3. Delete an account created by mistake
1. Run:
   - `make user-delete USER=<name>`
   - raw: `kubectl --context homelab -n identity exec deploy/keycloak -- sh -ec 'kc=/opt/keycloak/bin/kcadm.sh; $kc config credentials --server http://localhost:8080 --realm master --user "$KC_BOOTSTRAP_ADMIN_USERNAME" --password "$KC_BOOTSTRAP_ADMIN_PASSWORD"; id=$($kc get users -r homelab -q exact=true -q username=<name> --fields id --format csv --noquotes); $kc delete users/$id -r homelab'`

## If it goes wrong
- `Invalid password: minimum length 12`, or another policy message: nothing was created; run it again with a longer password.
- "User exists with same username": the name is taken. Delete it if it was a mistake (section 3), or pick another name.
- `Invalid username or password` on Keycloak, with `/admin/master/` in the address bar: that's the `master` realm's admin console. Sign in at `https://keycloak.<tailnet>/realms/homelab/account` or on the portal.

## Why it works
- [[Homelab gateway and sign-in]] — groups, roles, TOTP, and which address signs in where.
