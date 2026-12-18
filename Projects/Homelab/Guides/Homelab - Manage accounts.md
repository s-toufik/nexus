---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Manage accounts

> Create and disable Keycloak accounts.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. Create an account
1. `GROUP` is `homelab-users` or `homelab-admins`:
   - `make user-add USER=<name> GROUP=homelab-users`
   - raw: `kubectl --context homelab -n identity exec -it deploy/keycloak -- sh -c 'kc=/opt/keycloak/bin/kcadm.sh; $kc config credentials --server http://localhost:8080 --realm master --user "$KC_BOOTSTRAP_ADMIN_USERNAME" --password "$KC_BOOTSTRAP_ADMIN_PASSWORD" && $kc create users -r homelab -s username=<name> -s enabled=true -s "groups=[\"homelab-users\"]" -s "requiredActions=[\"UPDATE_PASSWORD\",\"CONFIGURE_TOTP\"]" && $kc set-password -r homelab --username <name> --temporary'`
2. Give the person the temporary password. At first sign-in on `https://homelab.<tailnet>` they set their own password and TOTP.

## 2. Disable an account
1. Run:
   - `make user-disable USER=<name>`
   - raw: `kubectl --context homelab -n identity exec deploy/keycloak -- sh -c 'kc=/opt/keycloak/bin/kcadm.sh; $kc config credentials --server http://localhost:8080 --realm master --user "$KC_BOOTSTRAP_ADMIN_USERNAME" --password "$KC_BOOTSTRAP_ADMIN_PASSWORD" && id=$($kc get users -r homelab -q exact=true -q username=<name> --fields id --format csv --noquotes) && $kc update users/$id -r homelab -s enabled=false'`
2. Remove their devices in the Tailscale admin console if they leave.

## If it goes wrong
- "User exists": the name is taken; disable or rename the old one in Keycloak's admin console.

## Why it works
- [[Homelab gateway and sign-in]] — groups, roles, TOTP.
