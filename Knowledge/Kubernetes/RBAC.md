---
type: concept
domain: Kubernetes
level: intermediate
tags: [concept, kubernetes, security]
updated: 2026-12-18
---

# RBAC

> Role-based access control: who (a user or a pod's **service account**) may do which **verbs** (get, list, create, delete…) on which **resources** (pods, secrets…), granted by **Roles** bound to **subjects**.

## Why it matters
Every call to the Kubernetes API is authorised by RBAC. A pod with too many rights is a cluster takeover waiting for a bug. And "role" thinking is general: Keycloak's realm roles, PostgreSQL roles and OpenBao policies all follow the same idea.

## How it works
- `Role` (in a namespace) / `ClusterRole` (cluster-wide): a list of rules `{apiGroups, resources, verbs}`.
- `RoleBinding` / `ClusterRoleBinding`: gives a role to subjects (users, groups, ServiceAccounts).
- A pod runs as a **ServiceAccount**; its token is mounted at `/var/run/secrets/kubernetes.io/serviceaccount/` — unless `automountServiceAccountToken: false`.
- `kubectl auth can-i list pods --as=system:serviceaccount:homelab:alloy` tests it.

## In our projects
- The app chart mounts **no token**: an app never talks to the Kubernetes API ([[kube-charts]]).
- The controllers that need the API get exactly their own ClusterRoles from their charts: Argo CD (everything it deploys), External Secrets (Secrets), Alloy and Prometheus (read nodes and pods), the Tailscale operator.
- People reach the API through the Tailscale operator's `api` proxy at `homelab-api.<tailnet>`: the tailnet policy lets admins in and makes them impersonate `system:masters` ([[Homelab cluster and network]]).
- At the application level, roles are Keycloak realm roles (`app:tasker`, `tool:use`) checked by each app, and groups (`homelab-admins`) bundle them ([[Access tokens and resource servers]]).

## Pitfalls we met
- A ServiceAccount token is also an identity outside Kubernetes: External Secrets signs in to OpenBao with its own. Who can read that token can read OpenBao's `kv/*` ([[OpenBao and External Secrets]]).

## Check yourself
1. What's the difference between a Role and a ClusterRole, and when do you need the latter?
> [!success]- Answer
> A Role grants rights in one namespace; a ClusterRole is cluster-wide. You need a ClusterRole for resources that aren't in a namespace (nodes, namespaces, CRDs), or for rights across every namespace, like Alloy reading nodes or Argo CD deploying everywhere.
2. Why does the chart default to no service-account token?
> [!success]- Answer
> Most pods never call the Kubernetes API. A mounted token would only help an attacker who breaks into the pod talk to the API with its rights. So the app chart sets `automountServiceAccountToken: false`.

## Go further
- [Using RBAC authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/).
- [RBAC good practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/).
