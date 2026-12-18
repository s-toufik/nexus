---
type: architecture
project: "[[Homelab]]"
order: 11
tags: [homelab, architecture, operations]
updated: 2026-12-18
---

# Homelab change cookbook

> To change X, edit Y, then run Z. Every change goes through git; the cookbook says which file owns what.

Previous: [[Homelab failure modes]]

**Do it:** [[Homelab guides]]

| To change | Edit | Then |
|---|---|---|
| a third-party chart's version | `gitops/versions.yaml` (Renovate opens these) | pull request, release |
| a third-party chart's settings | `gitops/values/<component>.yaml` | pull request, release |
| one of the homelab's own charts | `gitops/local/<chart>/` | pull request, release |
| an app's version | nothing by hand | `make deploy APP=<chart> VERSION=<X.Y.Z>` |
| an app's route, role, database, Kafka, client or secrets | `apps:` in `gitops/values.yaml` | pull request, release |
| a new app | `apps:` and `gitops/releases/<chart>.yaml` | [[Homelab - Add an app]] |
| a Kafka topic | `topics:` in `gitops/local/kafka/values.yaml` | pull request, release |
| a user role default | `userRoles` in `gitops/local/keycloak/values.yaml` | pull request, release |
| an alert | `gitops/local/observability/templates/rules.yaml` | pull request, release |
| who may reach what on the tailnet | `tailscale/policy.hujson` | pull request; the release applies it |
| a server setting | `ansible/roles/<role>/` or `ansible/inventory/group_vars/` | `make servers` |
| the k3s version | `k3s_version` in `group_vars/all.yml` | [[Homelab - Keep the servers running]] |
| OpenBao's policies or auth | `ansible/roles/openbao/` | `make openbao` |
| a secret value | nothing in git | `make secret-set` or `make secret-rotate` |
| a user | nothing in git | `make user-add`, `make user-disable` |
| the base chart of every app | [[kube-charts]] `charts/app/` | bump, publish, raise `app-chart-version` in the apps |

**Try a change before releasing it:** merge it to develop, `make pin VERSION=develop`, check, release, `make unpin`.
