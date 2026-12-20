---
type: path
track: Tours
time: ~6 h
projects: ["[[Homelab]]"]
tags: [path, tour]
updated: 2026-12-20
---

# Path - Tour of the homelab

> **Goal:** know the whole homelab end to end: what runs and where, how a change reaches it, where secrets live, how people get in, how it is watched and protected.
> **Time:** ~6 h. A complete first pass; the topic paths go deeper afterwards.
> **Before:** nothing, start here. **Then:** [[Path - Tour of Homelab UI]] · [[Path - Tour of the agent runtime]]. **All paths:** [[Paths]]

How each lesson works: **Learn** (definitions, how it works, an example from our code, a common mistake) → **Do** (👀 only looks, ✋ changes something, with its undo) → **Check** (answer before opening) → **You can now**.

## 1. What the homelab is · ~45 min

### Learn
**Definitions**
- **Homelab**: servers you run at home to host your own services and to learn operations. Ours is two: a mini PC and a laptop.
- **Platform**: the shared services apps run on: sign-in, secrets, databases, a message broker, observability, a model server.
- **Cluster**: the machines [[Kubernetes]] manages as one. Ours is one [[k3s]] cluster with two nodes.
- **Control plane** and **worker**: the control plane runs Kubernetes itself and what must outlive a broken app (delivery, secrets, observation); the worker runs the apps and their data.
- **Tailnet**: your private network of devices joined by [[Tailscale]]. The only way in.

**How it works**
![[Homelab.canvas]]

Layers, each giving something to the ones above:
```text
 apps            homelab-ui · Tasker · Kitchen · agents · notifications
 platform        Keycloak · OpenBao · PostgreSQL · Kafka · Prometheus, Loki, Tempo · llama-swap
 delivery        Argo CD: the cluster follows git
 orchestration   k3s: runs, connects and heals every container
 machines        Ubuntu, configured by Ansible
 network         Tailscale: private, encrypted, the only way in
```

**Example from our code:** `gitops/values.yaml` in [[homelab-infra]] lists every component and every app. Reading it is reading the platform.

**Common mistake:** seeing it as a heap of containers. It is a system with dependencies: Grafana signs in with Keycloak, Keycloak stores in PostgreSQL, PostgreSQL gets its password from OpenBao. When something fails, ask what it depends on.

### Do
1. 👀 `make status` → the two nodes and every Argo CD application with its sync and health.
2. 👀 Open `https://argocd.<tailnet>` and the `homelab` application: the tree of everything.

### Check
1. Why does the control plane run observability, and not the worker?
> [!success]- Answer
> So the thing that tells you the worker is broken doesn't break with it. If the worker dies, Prometheus, Alertmanager and Grafana still run and alert.
2. Grafana won't let you sign in. Name three components that could be the cause.
> [!success]- Answer
> Keycloak (the sign-in), PostgreSQL (Keycloak's storage), and OpenBao or External Secrets (the client secret Grafana reads). Follow the dependencies.

**You can now:** name every layer and what runs on each node.

## 2. The machines and the network · ~1 h

### Learn
**Definitions**
- **[[Ansible]]**: configures servers over SSH from roles that describe a state, changing only what differs.
- **Taint and toleration**: a taint keeps pods off a node unless they tolerate it. The control plane's taint keeps apps away.
- **Flannel**: the pod network between nodes. Ours runs inside WireGuard, over `tailscale0`.
- **Dummy interface**: a virtual interface inside one machine. `internal0` holds the same `<internal-ip>` on every node, so a pod reaches *its own node's* Garage.

**How it works**
![[Homelab - Servers, cluster and placement.excalidraw]]

- `make servers` runs the roles `base`, `firewall`, `power`, `tailscale`, `garage` and `k3s` on both servers.
- The nodes know each other only by their tailnet address; the firewall drops everything else from the LAN.
- Pods reach tailnet names through their node: CoreDNS forwards the tailnet zone to Tailscale.

**Example from our code:** `ansible/roles/k3s/templates/config.yaml.j2`: `node-ip` is the Tailscale address, and `flannel-iface` is `tailscale0`.

**Common mistake:** expecting the LAN to work. A device on the home network but off the tailnet reaches nothing, by design.

### Do
1. 👀 `kubectl --context homelab get nodes -o wide` → the internal IPs are tailnet addresses.
2. 👀 `kubectl --context homelab describe node <control-plane> | grep Taints` → `NoSchedule`.

### Check
1. Why does every node have the same `<internal-ip>`?
> [!success]- Answer
> Clients configured once (CloudNativePG, the snapshot jobs, k3s) talk to Garage at one address, and each lands on the Garage of the node it runs on. Garage copies the object to the other node.

**You can now:** explain where a pod runs, and how it reaches another node and the tailnet. Deeper: [[Homelab servers]], [[Homelab cluster and network]].

## 3. How a change reaches the cluster · ~1 h

### Learn
**Definitions**
- **[[GitOps and Argo CD|GitOps]]**: the cluster's desired state is in git; a controller makes the cluster match it.
- **Release**: a `vX.Y.Z` tag on main. Argo CD follows the newest one.
- **Snapshot**: a `vX.Y.Z-snapshot.N` tag on develop, deployed only on purpose.
- **Apps registry**: the `apps:` block that gives each app its route, role, database, Kafka rights, client and secrets.

**How it works**
![[Homelab - From a commit to the cluster.excalidraw]]

- Platform change: pull request to develop, then develop to main. The release workflow tags it and Argo CD deploys it.
- App version: the app's release tag starts homelab-infra's promote workflow, which opens a pull request changing one file, `gitops/releases/<chart>.yaml`. It merges itself and becomes a release. `make deploy APP=<chart> VERSION=<X.Y.Z>` does the same by hand, for a snapshot or a rollback.
- Once a version runs and is healthy, Argo CD posts `Deployed <app> <version>` to Slack; `make show-versions` lists what runs.

**Example from our code:** `gitops/templates/components.yaml` and `apps.yaml` turn each component and app into an Application, with its wave and sync options.

**Common mistake:** `kubectl edit` or `kubectl scale` on something Argo CD owns. It reverts it. Change git.

### Do
1. 👀 `kubectl --context homelab -n argocd get application homelab -o jsonpath='{.spec.source.targetRevision}'` → `*`.
2. 👀 `make show-versions` (raw: `kubectl --context homelab -n argocd get applications -o json | uv run python tools/versions.py`) → each app's version, sync, health and images.
3. ✋ `make pin VERSION=develop`, then `make status` → applications at develop's commit. Undo: `make unpin`.

### Check
1. Why does each app have its own release file instead of one shared versions file?
> [!success]- Answer
> Two deployments in flight would both edit the shared file and conflict. One file per chart means a deployment pull request never touches another's lines.

**You can now:** ship an app version and a platform change, and roll either back. Deeper: [[Homelab deployment]].

## 4. Secrets and sign-in · ~1 h 15 min

### Learn
**Definitions**
- **[[OpenBao and External Secrets|OpenBao]]**: the secret store, with policies, audit and snapshots.
- **ExternalSecret** and **PushSecret**: copy a path into a Kubernetes Secret, or a generated Secret into OpenBao.
- **[[Tailscale Kubernetes operator]]**: turns each Ingress into `<name>.<tailnet>` with a certificate.
- **Realm role**: a Keycloak role such as `app:tasker`; each app requires its own.

**How it works**
![[Homelab - Secrets from OpenBao to a pod.excalidraw]]

![[Homelab - How an Ingress becomes a tailnet address.excalidraw]]

- The cluster generates every password it can (databases, Kafka users, OIDC clients) and pushes it to OpenBao once. You give only outside credentials, with `make secret-set`.
- A member opens `https://homelab.<tailnet>`, signs in with Keycloak (password and TOTP), and the portal calls `/api/<app>` with a token each app checks.
- Every platform UI asks for Keycloak too: Argo CD, Grafana, OpenBao, Headlamp and Kafka UI by themselves; Prometheus, Alertmanager, Alloy and llama-swap through an oauth2-proxy that admits only `homelab-admins`. Headlamp acts on the Kubernetes API as you.

**Example from our code:** the `lib.external` template in `gitops/local/lib/templates/_secrets.tpl` builds every ExternalSecret the same way.

**Common mistake:** putting a secret in a values file "just for now". It lands in git, forever. Use `make secret-set`.

### Do
1. 👀 `make login`, then `bao kv list -mount=kv apps` → the apps with secrets.
2. 👀 `kubectl --context homelab get externalsecrets -A` → every one `SecretSynced`, except those waiting for you.
3. 👀 The portal's Platform page → open Prometheus: Keycloak, then the Prometheus UI ([[Homelab - Open a platform UI]]).

### Check
1. Who can read `kv/postgres/tasker-service`?
> [!success]- Answer
> External Secrets (policy `external-secrets`) and administrators signed in through Keycloak's `homelab-admins`. The app reads only its Kubernetes Secret.
2. A tailnet member without a Keycloak account opens the portal. What happens?
> [!success]- Answer
> The network lets them reach it; Keycloak stops them at the sign-in. Both layers are needed.

**You can now:** trace a secret from OpenBao to a pod, and a request from a browser to an app. Deeper: [[Homelab secrets]], [[Homelab gateway and sign-in]].

## 5. Data, observability and the AI layer · ~1 h

### Learn
**Definitions**
- **CloudNativePG**: an [[Operator]] that runs PostgreSQL: one database and role per app, nightly backups to Garage.
- **Strimzi**: runs Kafka; each app has a SCRAM user with ACLs on its topics.
- **Alloy**: collects logs on every node and receives the apps' OTLP, feeding Prometheus, Loki and Tempo.
- **llama-swap**: loads local models on demand behind one OpenAI-compatible endpoint.

**How it works**
- Data: [[Homelab data]]. Signals: [[Homelab observability]]. Models and agents: [[Homelab LLM and agent]].
- Probes call every address every minute; alerts reach you by email and Slack, and a heartbeat tells you if Alertmanager itself is down.

**Example from our code:** `gitops/local/observability/templates/rules.yaml`: every alert the homelab can raise.

**Common mistake:** trusting a backup you never restored. Try [[Homelab - Back up and restore]] on purpose.

### Do
1. 👀 In Grafana, Explore, Loki: `{namespace="apps"}` → the apps' logs.
2. 👀 `kubectl --context homelab -n databases get backups` → one per night.

### Check
1. The worker dies at 02:00. Which backups still exist?
> [!success]- Answer
> All of them: Garage keeps two copies, one per node, so the control plane's copy survives. What's lost is anything written since the last backup and WAL segment.

**You can now:** find a log line, a metric and a trace, and say where each kind of data is backed up.

## 6. Running it, and the principles inside · ~1 h

### Learn
- Security in layers: [[Homelab security model]].
- What breaks and how it looks: [[Homelab failure modes]].
- What to edit for each change: [[Homelab change cookbook]].
- Why it is built this way: [[Homelab decisions]].

| Principle | Concept | Where you saw it | Go deeper |
|---|---|---|---|
| The cluster follows git | [[GitOps and Argo CD]] | release tags, the apps registry | [[Path - Shipping changes]] |
| Servers as code | [[Ansible]] | `make servers` | [[Path - Linux, Git and the servers]] |
| One home for secrets | [[OpenBao and External Secrets]] | generated passwords, `make secret-set` | [[Path - Security and failure]] |
| Least privilege, defence in depth | [[Least privilege and defence in depth]] | tailnet grants, roles, NetworkPolicies, Pod Security | [[Path - Security and failure]] |
| Private by network | [[Tailscale]], [[Tailscale Kubernetes operator]] | tailnet-only addresses | [[Path - Networks you can reason about]] |
| Operators for stateful software | [[Operator]] | CloudNativePG, Strimzi | [[Path - Data]] |
| Backups outside what they protect | [[Object storage and Garage]] | Garage on both hosts | [[Path - Data]] |
| Three signals, linked | [[Observability]] | Alloy, Prometheus, Loki, Tempo, Grafana | [[Path - Seeing inside]] |

### Do
👀 Follow [[Homelab - Check the homelab]] from top to bottom.

**Milestone:** you can give a 10-minute tour of the homelab to another engineer: what runs and where, how a change reaches it, how it is protected, and where to look when it breaks.
