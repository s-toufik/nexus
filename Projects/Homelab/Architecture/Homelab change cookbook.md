---
type: architecture
project: "[[Homelab]]"
order: 11
tags: [homelab, architecture, operations]
updated: 2026-12-24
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
| an app's version | nothing: a tag `vX.Y.Z` on the app's main deploys it | `make deploy APP=<chart> VERSION=<version>` only for a snapshot or a rollback |
| an app's route, role, database, Kafka, client or secrets | `apps:` in `gitops/values.yaml` | pull request, release |
| a new app | `apps:` and `gitops/releases/<chart>.yaml` | [[Homelab - Add an app]] |
| a Kafka topic | `topics:` in `gitops/local/kafka/values.yaml` | pull request, release |
| a user role default | `userRoles` in `gitops/local/keycloak/values.yaml` | pull request, release |
| a platform UI with no sign-in | `consoles:` in `gitops/values.yaml`, and its card in `PORTAL_LINKS` | pull request, release |
| a card on the portal's Platform page | `PORTAL_LINKS` under `apps.homelab-ui.values.env`, with its `issues` link | pull request, release |
| a box or an arrow on the portal's Map | `description`, `kind`, `calls`, `map` of the app in `apps:`; a component's `map:` entry; `map.outside` for a service outside the cluster; `databases:` for a component's database | pull request, release |
| the chat's settings | `gitops/values/open-webui.yaml`; its sign-in and secrets in `gitops/local/chat/` | pull request, release |
| what a Keycloak group may do in the Kubernetes API | `kubernetes.clusterRoles` in `gitops/local/keycloak/values.yaml` | pull request, release |
| which tokens the Kubernetes API trusts | `k3s_oidc_*` in `ansible/roles/k3s/defaults/main.yml` | `make servers LIMIT=control_plane` |
| a deployment message | `notifications` in `gitops/values/argo-cd.yaml` | pull request, release |
| an alert | `gitops/local/observability/templates/rules.yaml` | pull request, release |
| who may reach what on the tailnet | `tailscale/policy.hujson` | pull request; the release applies it |
| a server setting | `ansible/roles/<role>/` or `ansible/inventory/group_vars/` | `make servers` |
| the k3s version | `k3s_version` in `group_vars/all.yml` | [[Homelab - Keep the servers running]] |
| OpenBao's policies or auth | `ansible/roles/openbao/` | `make openbao` |
| a secret value | nothing in git | `make secret-set` or `make secret-rotate` |
| a user | nothing in git | `make user-add`, `make user-disable` |
| the base chart of every app | [[kube-charts]] `charts/app/` | bump, publish, raise `app-chart-version` in the apps |

**Try a change before releasing it:** merge it to develop, `make pin VERSION=develop`, check, release, `make unpin`.
