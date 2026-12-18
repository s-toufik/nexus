---
type: concept
domain: Kubernetes
level: beginner
tags: [concept, kubernetes]
updated: 2026-12-18
---

# Probes

> Health checks Kubernetes runs against a container: **startup** (has it finished starting?), **readiness** (can it take traffic now?), **liveness** (is it stuck and should be restarted?).

## Why it matters
"The process is running" isn't "the service works". Probes let Kubernetes route traffic only to pods that are ready, restart the ones that hang, and know when a deploy really succeeded — Argo CD calls an Application Healthy only once its Deployments' pods are Ready.

## How it works
| Probe | When it fails | Typical check |
|---|---|---|
| startup | Container restarted after `failureThreshold × periodSeconds` | Slow starters (Keycloak, databases); other probes wait for it |
| readiness | Pod removed from its [[Service]]'s endpoints; *not* restarted | "Can I reach my database?" |
| liveness | Container restarted | "Am I deadlocked?" — keep it cheap and local |

Check kinds: `httpGet` (2xx/3xx = OK), `tcpSocket` (port open), `exec` (exit 0), `grpc`.

## In our projects
- Keycloak: startup on `/health/started` with up to 60 × 5 s, readiness `/health/ready`, liveness `/health/live`, on its management port 9000.
- Every app, from the app chart: startup on `/actuator/health` (up to 36 × 5 s), readiness `/actuator/health/readiness`, liveness `/actuator/health/liveness` ([[kube-charts]]). pycraftcore serves the three.
- homelab-ui: `/healthz` from nginx.
- llama-swap: `/health`, with a long startup allowance, because loading a model takes minutes.
- Argo CD waits for readiness before it calls a sync Healthy, and the blackbox exporter probes each tailnet address from outside ([[Homelab observability]]).

## Pitfalls we met
- **Liveness that depends on another service** (the database) restarts healthy pods when the database blips — cascading restarts. Put dependencies in readiness, not liveness.
- **Readiness that depends on an *optional* service** takes the whole service away for one missing piece: agent-toolbox stays ready when an MCP server is down and lists it in `/actuator/health` instead ([[Start order and dependencies]]).
- A liveness probe without a startup probe can kill a slow starter in a loop.
- `Running 0/1` = readiness failing; read the Events in `kubectl describe pod`.

## Check yourself
1. Your API's database is down for 30 s. Which probe should notice, and what should happen to the pod?
> [!success]- Answer
> Readiness: the pod is taken out of its Service's endpoints until the database is back, and not restarted. Liveness must not notice it: restarting would fix nothing and cause restarts across every pod that uses the database.
2. Why does Keycloak have a startup probe?
> [!success]- Answer
> It takes a long time to start (up to 60 × 5 s). Without a startup probe, liveness would kill it before it finished, in a loop. The startup probe holds the other probes back until it has started.

## Go further
- [Liveness, readiness and startup probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/).
- [Configure probes (task)](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/).
