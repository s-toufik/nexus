---
type: concept
domain: Kubernetes
level: intermediate
tags: [concept, kubernetes]
updated: 2026-12-18
---

# Operator

> A program running in the cluster that knows how to operate one kind of software — a database, a broker — exposed as a new kind of Kubernetes object (a **custom resource**). You declare "a PostgreSQL cluster with these roles", the operator does what a DBA would.

## Why it matters
Kubernetes knows how to keep pods running, not how to fail over a database, rotate a role's password or take a consistent backup. Operators encode that expertise as a controller with the same reconciliation loop as the built-in ones ([[Kubernetes]]).

## How it works
- A **CustomResourceDefinition** (CRD) adds a type to the API: `clusters.postgresql.cnpg.io`.
- The operator watches objects of that type and creates the real resources (pods, Services, Secrets, PVCs), then keeps them matching — and reports progress in the object's `status`.
- `kubectl get clusters.postgresql.cnpg.io -n databases` works like any built-in object.

## In our projects
The [[Homelab]] runs its data and plumbing through operators:

| Operator | Its objects | What it does for us |
|---|---|---|
| **CloudNativePG** | `Cluster`, `Database`, `ScheduledBackup` | runs PostgreSQL from the `postgres` chart: `postgres-rw`, TLS, `managed.roles` with each role's password Secret, one database per consumer, WAL archiving to Garage ([[Homelab data]]) |
| **Strimzi** | `Kafka`, `KafkaTopic`, `KafkaUser` | runs Kafka in KRaft mode; a `KafkaUser` per app with exactly its ACLs |
| **External Secrets** | `ExternalSecret`, `PushSecret`, `ClusterSecretStore` | copies OpenBao into Secrets, pushes generated passwords to OpenBao ([[OpenBao and External Secrets]]) |
| **Tailscale** | `ProxyGroup`, Ingresses of class `tailscale` | turns Ingresses into tailnet addresses ([[Tailscale Kubernetes operator]]) |
| **Prometheus** | `ServiceMonitor`, `PrometheusRule` | scrape targets and alert rules declared next to what they watch |

- **Reloader** is a small controller without a CRD: it watches Secrets and ConfigMaps and restarts what uses them.

## Pitfalls we met
- Role status: `kubectl --context homelab -n databases get clusters.postgresql.cnpg.io postgres -o jsonpath='{.status.managedRolesStatus}'` — a role the operator couldn't create shows there, not in pod logs.
- CRDs must exist before objects of their type. Argo CD syncs the operators in earlier waves, and `SkipDryRunOnMissingResource` lets a later object wait for its CRD instead of failing ([[Homelab deployment]]).

## Check yourself
1. What's a CRD, and what's the difference between installing one and running an operator?
> [!success]- Answer
> A CRD adds a new object type to the API, so you can store objects like `Cluster`. On its own nothing happens to them. The operator is the controller that watches them and creates and maintains the real resources.
2. Name three things CloudNativePG does that a plain StatefulSet wouldn't.
> [!success]- Answer
> Any three of: creating and updating the PostgreSQL roles and their passwords from Secrets (and re-applying them when a `cnpg.io/reload` Secret changes); failover and switchover between instances; issuing TLS certificates; creating the `-rw` Service that always points to the primary; creating databases; backups and WAL archiving; a metrics exporter.

## Go further
- [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/), [Custom resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/).
- [CloudNativePG docs](https://cloudnative-pg.io/documentation/current/).
- [Reloader](https://github.com/stakater/Reloader).
