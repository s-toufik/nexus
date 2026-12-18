---
type: concept
domain: Kubernetes
level: beginner
tags: [concept, kubernetes]
updated: 2026-12-18
---

# Deployment and StatefulSet

> Controllers that keep pods running. A **Deployment** runs interchangeable pods (any copy will do); a **StatefulSet** runs pods with a stable identity and their own volume each (databases).

## Why it matters
You never create pods directly — a controller does, and recreates them when they die or when you change the template. Picking the right one decides how updates, names and storage behave.

## How it works
| | Deployment | StatefulSet |
|---|---|---|
| Pod names | random (`keycloak-7f9c…`) | ordered (`openbao-0`, `openbao-1`) |
| Volumes | shared claim, or none | one claim per pod (`volumeClaimTemplates`) that follows it |
| Updates | rolling: new pods up, old down | one at a time, in order |
| Use | stateless services | databases, brokers |

- **Rolling update** (Deployment default): start a new pod, wait until Ready, stop an old one. Zero downtime — if both can run at once.
- **Recreate**: stop all old pods, then start new ones. Needed when two copies can't coexist (the same `ReadWriteOnce` volume, or a schema only one version may write).
- Changing anything in the **pod template** (image, env, an annotation) triggers a rollout; `kubectl rollout restart` changes an annotation on purpose.
- `kubectl rollout status`, `rollout undo` — though with Argo CD, git decides what runs, and `undo` is reverted at the next sync.

## In our projects
- The `app` chart renders every app as a **Deployment**, with `strategy: Recreate` as soon as it has a `persistence:` volume: a `ReadWriteOnce` claim can't be mounted by the old and new pod on two nodes at once ([[kube-charts]]).
- **StatefulSets** are what third-party charts use for stateful pieces: OpenBao (`openbao-0`, its Raft data on its own claim), Loki, Tempo, Prometheus and Alertmanager.
- **Neither**: CloudNativePG and Strimzi manage their pods themselves (`postgres-1`, `kafka-combined-0`), because a database or a broker needs more than "start in order": failover, switchover, rolling restarts that know who's the leader ([[Operator]]).
- Restart one app: `kubectl --context homelab -n apps rollout restart deployment/<app>`.

## Pitfalls we met
- A rolling update that hangs: the new pod never gets Ready ([[Probes]]), so the old one stays, and Argo CD shows the Application `Progressing`, then `Degraded`. Nothing breaks for users.

## Check yourself
1. Why does an app with a volume get `Recreate` instead of a rolling update?
> [!success]- Answer
> Its claim is `ReadWriteOnce`: one node mounts it at a time. A rolling update starts the new pod first, possibly on another node, and it would wait for a volume the old pod still holds. `Recreate` stops the old pod first, with a short gap.
2. What makes OpenBao a StatefulSet rather than a Deployment?
> [!success]- Answer
> Each member needs a stable identity and its own volume: `openbao-0` keeps its name, its Raft peer id and its claim across restarts, and its data follows it. Deployment pods are interchangeable and would share a claim or have none.

## Go further
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/).
- [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/).
