---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-20
---

# Homelab - Roll back

> Go back to the last version that worked, for one app or the whole platform.

**Where:** your Mac, in homelab-infra · **All guides:** [[Homelab guides]]

## 1. One app
1. Deploy the previous version:
   - `make deploy APP=<chart> VERSION=<previous X.Y.Z>`
   - raw: `gh workflow run promote.yml -R <owner>/homelab-infra -f app=<chart> -f version=<previous X.Y.Z>`
2. Check: Slack says `Deployed <app> <previous X.Y.Z>`, or `make show-versions` shows it.
3. If that version needs an older schema, restore the database first ([[Homelab - Back up and restore#3. Restore PostgreSQL]]).

## 2. The platform
1. Deploy the last good release:
   - `make pin VERSION=<vX.Y.Z>`
   - raw: `cd ansible && uv run ansible-playbook playbooks/pin.yml -e 'cluster_bootstrap_revision=<vX.Y.Z>'`
2. Fix the cause and release it ([[Homelab - Deploy a change]]).
3. Follow the newest release again:
   - `make unpin`
   - raw: `cd ansible && uv run ansible-playbook playbooks/pin.yml -e 'cluster_bootstrap_revision=*'`

## If it goes wrong
- [[Homelab - Troubleshooting]].

## Why it works
- [[Homelab deployment]] — tags make every state nameable.
