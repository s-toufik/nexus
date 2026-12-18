---
type: path
track: Platform
time: ~10 h
projects: ["[[Homelab]]"]
tags: [path]
updated: 2026-12-18
---

# Path - Containers and Kubernetes

> **Goal:** read any pod's state and explain it; know what each Kubernetes object is for, how our charts use it, and which one to reach for.
> **Time:** ~10 h over 3–4 sessions.
> **Before:** [[Path - Linux, Git and the servers]] · [[Path - Networks you can reason about]]. **Then:** [[Path - Shipping changes]] · [[Project - Follow a request]]. **All paths:** [[Paths]]

## Principles → projects
| Principle | Where it lives in our projects |
|---|---|
| Containers are isolated processes | every pod; k3s' containerd; `k3s crictl` on a server |
| Desired state and reconciliation | Deployments recreate deleted pods; Argo CD and the operators keep everything as declared |
| Stable names in front of moving pods | `postgres-rw`, `keycloak`, `kafka-kafka-bootstrap` Services |
| Configuration outside the image | the app chart's `env:`; Secrets written by External Secrets from OpenBao |
| Health decides traffic and restarts | startup, readiness and liveness probes on every app's `/actuator/health` |
| Tasks vs servers | Jobs (migrations), CronJobs (Kitchen's refreshes, the conversation purge, OpenBao snapshots) |

## Warm-up (optional, from the paths before)
1. What does `10.43.0.0/16` hold in k3s?
> [!success]- Answer
> Service IPs. Pods are in `10.42.0.0/16`.

## 1. Containers are processes · ~1.5 h

### Learn
**Definitions**
- **Container** — a Linux process isolated by **namespaces** (its own view of processes, network, mounts, hostname) and limited by **cgroups** (CPU, memory) ([[Containers]]).
- **Image** — the read-only files and metadata a container starts from, named `registry/repository:tag`, identified for sure by its **digest** ([[Container image]]).
- **Runtime** — the program that creates containers: containerd in k3s.
- **Pull policy** — `IfNotPresent` uses a cached image if the tag is there; `Always` asks the registry every start.

**How it works**
The kubelet asks containerd to start a container from an image: containerd unpacks the layers, creates namespaces and cgroups, and runs the image's command as PID 1 inside them. To the host it's an ordinary process.

**Example from our projects** — an app's image reference, rendered from its chart's version (`gitops/releases/homelab-ui.yaml`):
```text
ghcr.io/<owner>/homelab-ui:3.0.1      ← tag: a name the publisher could move
sha256:<64 hex characters>            ← digest: the exact content running
```
`kubectl … -o jsonpath='{…imageID}'` shows the digest — the only proof of which build runs.

**Common mistake** — rebuilding and pushing the same tag: `IfNotPresent` keeps the old cached image. Release a new version instead.

### Do
1. 👀 In a root shell on the worker (`tailscale ssh root@<worker>`): `k3s crictl ps | head`; `k3s crictl images | grep ghcr.io`.
2. 👀 `ps -eo pid,user,comm | grep -E 'postgres|java|nginx'` → containers as host processes, numeric users.
3. 👀 `kubectl --context homelab -n apps get pod -l app.kubernetes.io/name=homelab-ui -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'; echo`.

### Check
1. Why is `postgres` visible in the worker's `ps`, and what does that say about containers versus VMs?
> [!success]- Answer
> A container is a host process isolated by namespaces and cgroups; the kernel is shared, so the host sees it. A VM runs its own kernel, invisible in the host's process list.

**You can now:** explain what a container is and which build is running.

## 2. The control loop · ~1 h

### Learn
**Definitions**
- **Object** — a record in the Kubernetes API (`Pod`, `Deployment`, `Service`…) with a `spec` (desired) and a `status` (observed).
- **Controller** — a loop that compares spec and status and acts to close the gap.
- **Namespace** — a folder for objects; ours by role: `apps`, `databases`, `kafka`, `identity`, `llm`, `monitoring`, `argocd`, `openbao`, `tailscale`…
- **Label / selector** — key-value tags (`app.kubernetes.io/name: homelab-ui`) and queries on them; how objects find each other.

**How it works**
```text
you ─ YAML ─► API server ─► etcd (desired)       controllers: observe → compare → act → repeat
                                 └─► scheduler picks a node ─► kubelet starts containers ─► status reported back
```

**Example from our projects** — the labels every pod gets from the chart, and how commands use them:
```yaml
labels:
  app.kubernetes.io/name: homelab-ui
  app.kubernetes.io/instance: homelab-ui
```
`kubectl --context homelab -n apps logs -l app.kubernetes.io/name=homelab-ui` finds the pods by label, never by pod name (pod names change).

**Common mistake** — `kubectl delete pod` or `kubectl scale --replicas=0` to "stop" a service: the Deployment makes a new pod, and Argo CD puts the replica count from git back. Change `replicas` in git ([[Homelab - Stop, start and scale]]).

### Do
1. 👀 `kubectl --context homelab get nodes -o wide` → two nodes, each with its Tailscale address as `INTERNAL-IP`.
2. ✋ `kubectl --context homelab -n apps delete pod -l app.kubernetes.io/name=homelab-ui`, then `kubectl --context homelab -n apps get pods -l app.kubernetes.io/name=homelab-ui -w` → a new pod within seconds. Nothing to undo.

### Check
1. Who created the new pod, and how did it know to?
> [!success]- Answer
> The Deployment's controller (through its ReplicaSet): desired 1 replica, observed 0 → create one. The reconciliation loop.

**You can now:** predict what Kubernetes does when something changes. Deep dive: [[Kubernetes]] · [[k3s]].

## 3. Workloads and their identity · ~2 h

### Learn
**Definitions**
- **Pod** — one or more containers sharing an IP and volumes, scheduled together ([[Pod]]).
- **Deployment** — keeps N interchangeable pods; rolling updates. **StatefulSet** — pods with stable names (`openbao-0`) and one volume each ([[Deployment and StatefulSet]]).
- **requests / limits** — CPU and memory reserved for scheduling / the hard ceiling (above the memory limit: `OOMKilled`).
- **Rollout strategy** — `RollingUpdate` (new up, then old down) or `Recreate` (old down, then new up).
- **Operator** — a controller that operates one kind of software from a custom resource ([[Operator]]).

**How it works**
Every app is a Deployment from the `app` chart. It switches to `Recreate` when the app has a volume: a `ReadWriteOnce` volume can't be shared by the old and the new pod. Stateful software comes with an operator instead: CloudNativePG for PostgreSQL, Strimzi for Kafka.

**Example from our projects** — PostgreSQL as declared to its operator (`gitops/local/postgres/values.yaml`, excerpt):
```yaml
instances: 1
storage: 20Gi
resources:
  requests:
    cpu: 100m
    memory: 512Mi
  limits:
    memory: 1536Mi
parameters:
  max_connections: "200"
  shared_buffers: 256MB
```
1. `instances: 1` — one pod, `postgres-1`; CloudNativePG would add replicas and fail over if it were more.
2. `shared_buffers: 256MB` — PostgreSQL's cache stays well under the 1.5 Gi limit, leaving room for connections and the OS.
3. `requests` reserve 512 Mi for scheduling; `limits` kill it above 1.5 Gi.

**Common mistake** — a memory limit without matching the software's own cache settings: it grows to its default cache and is `OOMKilled`.

### Do
1. 👀 `kubectl --context homelab -n apps get deploy`; `kubectl --context homelab -n openbao get statefulset,pods`.
2. 👀 `kubectl --context homelab -n databases get clusters.postgresql.cnpg.io` → PostgreSQL is run by an operator.
3. 👀 `kubectl --context homelab top pods -A --sort-by=memory | head` → memory per pod, against the limits in each app's `values.yml`.

### Check
1. A pod shows `OOMKilled`. What happened and what do you change?
> [!success]- Answer
> It exceeded its memory limit and the kernel killed it. Fix a leak or tune the software's caches, or raise `resources.limits.memory`: in the app's `devops/helm/values.yml` and release it, or in its `values:` in the apps registry.

## 4. Finding each other: Services · ~1 h

### Learn
**Definitions**
- **Service** — a stable virtual IP and DNS name in front of the pods matching its selector ([[Service]]).
- **EndpointSlice** — the list of Ready pod IPs behind a Service.
- **ClusterIP** — the default type: reachable inside the cluster only.

**How it works**
Only pods passing their readiness probe are in the EndpointSlice; traffic to the Service IP is forwarded to one of them.

**Example from our projects** — what an app with `database: true` receives (`gitops/local/postgres/templates/consumers.yaml`, the Secret's keys):
```text
DATABASE_HOST      postgres-rw.databases.svc
DATABASE_PORT      5432
DATABASE_NAME      tasker_service
DATABASE_USER      tasker_service
DATABASE_PASSWORD  <password>
```
`postgres-rw` is a Service CloudNativePG keeps pointing at the primary — the pod can change, the name doesn't. `.databases.svc` reaches it from another namespace.

**Common mistake** — connecting to a pod IP: it changes at every restart.

### Do
👀 `kubectl --context homelab -n databases get svc postgres-rw`; `kubectl --context homelab -n identity get endpointslices -l kubernetes.io/service-name=keycloak`.

### Check
1. A pod is `Running` but `0/1` Ready. Does its Service send it traffic?
> [!success]- Answer
> No: only Ready pods are in its endpoints.

## 5. Config, secrets and data · ~2 h

### Learn
**Definitions**
- **ConfigMap / Secret** — key-value objects mounted as files or env variables; Secrets are base64-encoded, encrypted at rest only if the cluster does it (k3s here) ([[ConfigMap and Secret]]).
- **PersistentVolumeClaim** — a request for storage; k3s' local-path provisioner makes a folder per claim on the node ([[Volumes]]).
- **emptyDir** — scratch space for the pod's life; the app chart's `writablePaths` uses it beside a read-only root filesystem.
- **ExternalSecret** — asks External Secrets to copy keys from OpenBao into a Secret, and keeps it current ([[OpenBao and External Secrets]]).
- **Reloader** — restarts pods when a ConfigMap or Secret they use changes.

**How it works**
Values become env variables. Each registry entry adds Secrets as `envFrom`: `<app>-postgres` for a database, `<app>-kafka` for Kafka, `<app>-oidc` for a client, `<app>-secrets` for its own keys. External Secrets writes each one from OpenBao and refreshes it every 15 minutes; Reloader rolls the Deployment when one changes.

**Example from our projects** — how the app chart picks the Secrets (`charts/app/templates/_helpers.tpl`, excerpt):
```text
{{- if $root.Values.global.app.database }}{{ $envFrom = append $envFrom (printf "%s-postgres" $name) }}{{ end }}
{{- if $root.Values.global.app.kafka }}{{ $envFrom = append $envFrom (printf "%s-kafka" $name) }}{{ end }}
{{- if $root.Values.global.app.client }}{{ $envFrom = append $envFrom (printf "%s-oidc" $name) }}{{ end }}
```
1. The registry decides: `database: true` in `gitops/values.yaml` is all an app needs to receive its connection settings.
2. No password ever appears in values or git: the pod reads the Secret, which External Secrets wrote from OpenBao.

**Common mistake** — a key the app needs but nobody stored in OpenBao: the ExternalSecret reports `SecretSyncedError`, and the pod sits in `CreateContainerConfigError`. `make secret-set` stores it ([[Homelab - Manage secrets]]).

### Do
1. 👀 `kubectl --context homelab -n apps get externalsecrets` → every one `SecretSynced`.
2. 👀 `kubectl --context homelab get pvc -A`; on the worker, `ls /var/lib/rancher/k3s/storage/ | head`.

### Check
1. You rotate an app's secret in OpenBao. How does the app pick it up, and how long can it take?
> [!success]- Answer
> External Secrets rewrites the Secret at its next refresh, within 15 minutes; Reloader sees the Secret change and rolls the Deployment, so new pods start with the new value.

## 6. Health and tasks · ~1.5 h

### Learn
**Definitions**
- **Startup / readiness / liveness probe** — finished starting? / take traffic now? / stuck, restart me? ([[Probes]]).
- **Job / CronJob** — runs to completion / on a schedule; Helm **hooks** run Jobs on deploy ([[Jobs and CronJobs]]).

**How it works**
Readiness gates traffic (and Argo CD's health); liveness restarts; startup holds the other two off until the app has started.

**Example from our projects** — the app chart's defaults, which every app inherits (`charts/app/values.yaml`):
```yaml
probes:
  startup:
    httpGet:
      path: /actuator/health
      port: http
    periodSeconds: 5
    failureThreshold: 36
  readiness:
    httpGet:
      path: /actuator/health/readiness
      port: http
    periodSeconds: 10
  liveness:
    httpGet:
      path: /actuator/health/liveness
      port: http
    periodSeconds: 20
    failureThreshold: 6
```
Startup allows 36 × 5 s = 3 minutes to boot; then readiness every 10 s; liveness restarts it only after 6 × 20 s = 2 minutes of failures.

**Common mistake** — a liveness probe that checks the database: a database blip restarts every app at once.

### Do
1. 👀 `kubectl --context homelab -n apps get jobs,cronjobs` → the last `<app>-migrations` Jobs and the scheduled ones.
2. 👀 `kubectl --context homelab -n apps logs job/tasker-service-migrations | tail -5` → the migrations applied, or none pending.

### Check
1. Why should liveness never check a dependency?
> [!success]- Answer
> When the dependency blips, every pod's liveness fails and Kubernetes restarts them all, making the outage worse. Dependencies belong in readiness.

**Milestone:** given `make status`, you can say what each state means and the next command to run ([[Homelab failure modes]]).
