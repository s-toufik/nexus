---
type: index
project: "[[Homelab]]"
tags: [index, homelab]
updated: 2026-12-25
---

# Homelab guides

> One guide per job, steps only. The explanations are in the architecture notes each guide links.

## Set it up once
- [[Homelab - Set up Tailscale]]
- [[Homelab - Set up GitHub]]
- [[Homelab - Prepare a server]]
- [[Homelab - Build the homelab from zero]]

## Change it
- [[Homelab - Release an app]] — a new version of an app: a tag deploys it.
- [[Homelab - Deploy a change]] — a change to the platform.
- [[Homelab - Add an app]]
- [[Homelab - Change a chart]]
- [[Homelab - Add a server]]
- [[Homelab - Roll back]]

## Run it
- [[Homelab - Check the homelab]]
- [[Homelab - Open a platform UI]]
- [[Homelab - Talk with the agents]]
- [[Homelab - Manage accounts]]
- [[Homelab - Manage secrets]]
- [[Homelab - Connect to the databases]]
- [[Homelab - Migrate the database]]
- [[Homelab - Use Kafka]]
- [[Homelab - Use observability]]
- [[Homelab - Run the LLM and agent]]
- [[Homelab - Use the LLM gateway]] — agent-llm: call it, its admin UI, keys.
- [[Homelab - Keep the servers running]]
- [[Homelab - Stop, start and scale]]
- [[Homelab - Back up and restore]]

## When it breaks
- [[Homelab - Troubleshooting]]
- [[Homelab - Rebuild a server]]
- [[Homelab - Reset the homelab]]

## Reference
- [[Homelab - Every make command]]

## Common questions
| Question | Guide |
|---|---|
| How do I ship a new version of an app? | [[Homelab - Release an app#1. Release it in its repository]] |
| Which version runs? | [[Homelab - Check the homelab#1. The overview]] |
| How do I restart some apps? | [[Homelab - Stop, start and scale#2. Restart an app or a component]] |
| Where are Prometheus, Kafka UI and Headlamp? | [[Homelab - Open a platform UI]] |
| How do I chat with an agent? | [[Homelab - Talk with the agents]] |
| Where do I report a problem with a UI? | its card's **Issues** on [[Homelab UI page - Platform]] |
| How do I try a change before releasing it? | [[Homelab - Deploy a change#2. Try it on the cluster]] |
| Where is a password? | [[Homelab - Manage secrets#4. Read a value]] |
| How do I get the database back as it was? | [[Homelab - Back up and restore#3. Restore PostgreSQL]] |
| Why is an application `Degraded`? | [[Homelab - Troubleshooting]] |
| What did a service log? | [[Homelab - Check the homelab#3. What a service logged]] |
| How do I give someone access? | [[Homelab - Manage accounts]] |
| How do I upgrade Kubernetes? | [[Homelab - Keep the servers running#1. Upgrade k3s]] |
