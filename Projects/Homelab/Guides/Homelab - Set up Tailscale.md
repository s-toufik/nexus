---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Set up Tailscale

> Once per tailnet: turn on what the homelab needs and create its two OAuth clients.

**Where:** the Tailscale admin console · **All guides:** [[Homelab guides]]

## 1. Turn on names and certificates
1. In DNS, turn on MagicDNS and HTTPS certificates.

## 2. Load the policy
1. In Access controls, paste `tailscale/policy.hujson` from homelab-infra and save.
2. Check: the tags `tag:server`, `tag:k8s-operator`, `tag:k8s-api` and `tag:k8s-ingress` appear in the policy → it saves without errors.

## 3. Create the OAuth clients
1. In Settings, OAuth clients, create the **operator** client: scopes `Devices Core`, `Auth Keys` and `Services`, all write, tag `tag:k8s-operator`.
2. Save its ID and secret in your password manager. You need them once, for [[Homelab - Build the homelab from zero]].
3. Create the **policy** client: scope `Policy File`, write.
4. Save its ID and secret for [[Homelab - Set up GitHub]].

## If it goes wrong
- A tag can't be chosen for the client: the policy isn't saved yet, or the tag has no owner.

## Why it works
- [[Homelab gateway and sign-in]] — what the tags and auto-approval do.
- [[Tailscale Kubernetes operator]]
