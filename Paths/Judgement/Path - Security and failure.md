---
type: path
track: Judgement
time: ~9 h
projects: ["[[Homelab]]", "[[Agent toolbox]]", "[[Homelab UI]]"]
tags: [path]
updated: 2026-12-18
---

# Path - Security and failure

> **Goal:** think like the person on call: name every layer of defence and what it stops, and debug any failure from symptom to cause with a method.
> **Time:** ~9 h.
> **Before:** [[Path - The front door]] · [[Path - Shipping changes]]. **Then:** [[Project - Game day]]. **All paths:** [[Paths]]

## Principles → projects
| Principle | Where it lives in our projects |
|---|---|
| Threat modelling | the layers table in [[Homelab security model]] |
| Defence in depth | reach → servers → transport → identity → authorisation → workloads → secrets → change → recovery |
| Least privilege | one database role and one realm role per app, Kafka ACLs, the read-only `mcp` role, no service-account token in pods |
| Secrets lifecycle | generated in the cluster, kept in OpenBao, copied by External Secrets, applied by Reloader |
| Prove, don't assume | `make check` (manifests, tailnet policy tests), Argo CD health, probes and alerts |
| A debugging method | status → describe → logs → events → network |

## Warm-up (optional)
1. Name three ways a request is refused before an app does any work.
> [!success]- Answer
> The device isn't in the tailnet, or the policy doesn't grant it the address (no route at all); no valid token (401); a token without the app's role (403).

## 1. Defence in depth · ~2.5 h

### Learn
**Definitions**
- **Threat model** — who you defend against and what they could do ([[Least privilege and defence in depth]]).
- **Attack surface** — everything reachable by an attacker.
- **Blast radius** — what one compromised piece can reach.
- **Defence in depth** — independent layers, each assuming the one before can fail.
- **Least privilege** — each user and program gets only what it needs.

**How it works** — for each threat, list every layer in its way; a design is sound when no single failure exposes everything.

**Example from our projects** — one threat traced through the layers: *a malicious web page you visit while signed in*.
| Layer | Stops it because |
|---|---|
| Identity | the apps never read cookies: its cross-site `fetch` carries nothing they accept |
| Origin | to add your token it would have to read it, which another origin can't; the header would also need a CORS preflight nobody approves |
| Page | homelab-ui's Content-Security-Policy runs scripts only from the portal itself |
| Authorisation | a stolen token still carries only your roles, and expires within 5 minutes |

**Common mistake** — one strong wall and nothing behind it ("it's on Tailscale, so it's safe"): a stolen laptop that's signed in is on the tailnet.

### Check
1. A compromised homelab-ui container: what limits it?
> [!success]- Answer
> Non-root, read-only root filesystem, no capabilities, no service-account token, Pod Security `restricted`. It holds no secrets — a public client knows only the issuer and its client id. It serves static files, so the main risk is serving bad JavaScript, which would act with the signed-in person's token and roles; that's why images are built, scanned and signed only by CI on tags.

## 2. Secrets and rights · ~2.5 h

### Learn
**Definitions**
- **Secret lifecycle** — generate, store, deliver, rotate, revoke ([[Secrets management]]).
- **ServiceAccount / Role / RoleBinding** — a pod's identity and its API rights ([[RBAC]]).
- **securityContext** — user, capabilities, seccomp, read-only root ([[Pod security context]]).
- **Capability** — one slice of root's power (`NET_BIND_SERVICE`: bind ports < 1024).

**How it works**
A password the cluster can make is generated there and pushed to OpenBao once; from then on OpenBao is the source of truth. External Secrets copies each one into the Secrets pods read and refreshes them; Reloader restarts the pods when one changes ([[Homelab secrets]]).

**Example from our projects** — the push, from the shared library chart (`gitops/local/lib/templates/_secrets.tpl`, excerpt), and what every app pod gets from the app chart (`charts/app/templates/_helpers.tpl`, excerpt):
```yaml
kind: PushSecret
spec:
  updatePolicy: IfNotExists
  deletionPolicy: None
  selector:
    generatorRef:
      kind: ClusterGenerator
      name: password
```
```yaml
automountServiceAccountToken: false
securityContext:
  runAsNonRoot: true
  seccompProfile:
    type: RuntimeDefault
containers:
  - securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
          - ALL
```
1. `IfNotExists` — the cluster never overwrites a value you rotated in OpenBao; `deletionPolicy: None` — deleting the chart never deletes the secret.
2. No token, no capabilities, no writable root: a compromised app can't talk to the Kubernetes API or change its own files.

**Common mistake** — a Secret value in a values file "just for now": it's in git forever, and the repository is public.

### Do
1. 👀 `kubectl --context homelab auth can-i list secrets -n apps --as=system:serviceaccount:apps:default` → `no`.
2. 👀 `kubectl --context homelab -n apps get pod -l app.kubernetes.io/name=homelab-ui -o jsonpath='{.items[0].spec.containers[0].securityContext}'; echo`.
3. 👀 `make login` (raw: `BAO_ADDR=https://bao.<tailnet> bao login -method=oidc`), then `BAO_ADDR=https://bao.<tailnet> bao kv metadata get -mount=kv postgres/tasker-service` → its versions and when each was written.

### Check
1. Trace tasker-service's database password from its creation to the process. Where is it encrypted, where plain?
> [!success]- Answer
> Generated in the cluster, pushed once to OpenBao `postgres/tasker-service` (encrypted at rest there). External Secrets reads it and writes `role-tasker-service` for the operator and `tasker-service-postgres` for the app, stored encrypted in etcd by k3s. The kubelet decrypts it and injects it as environment variables: plain in the process's memory and environment.

## 3. Failure, decoded · ~2.5 h

### Learn
**Definitions**
- **Symptom / cause** — what you see / what's wrong; debug from the first to the second, one layer at a time ([[Homelab failure modes]]).
- **Pod states** — `Pending`, `ContainerCreating`, `ImagePullBackOff`, `CreateContainerConfigError`, `CrashLoopBackOff`, `Running 0/1`.
- **Events** — what Kubernetes did and why, at the bottom of `kubectl describe`.

**How it works — the method**
1. `make status` → which Application isn't `Synced` and `Healthy`. 2. `kubectl describe pod` → Kubernetes' reason. 3. `kubectl logs` (`--previous` for the crash before the restart) → the app's reason. 4. Events and the Argo CD Application's message → what the controllers tried. 5. A request from another pod or your Mac → the network.

**Example from our projects** — a real one, decoded: *PostgreSQL in `CrashLoopBackOff`*. Logs: "could not send stop signal: Permission denied". Not PostgreSQL's fault: the host kernel had moved to stacked [[AppArmor]] profiles, and containerd's older profile blocked signals inside the container. Fix: k3s v1.37.4, which ships the fixed profile, then a reboot so containerd loads it. Four layers, from a pod state to the kernel.

**Common mistake** — restarting things until it works: the cause stays, and comes back at 3 a.m.

### Check
1. A pod is `Running 0/1` for ten minutes. Two causes, and the command that tells them apart?
> [!success]- Answer
> The app isn't ready (a dependency down, still booting) or the readiness probe is wrong (port or path). `kubectl describe pod` shows the probe failures and their messages; the logs show what the app waits for.
2. An Application is `Synced` but `Degraded`, and its pod shows `CreateContainerConfigError`. Cause and fix?
> [!success]- Answer
> A Secret the pod reads doesn't exist: its ExternalSecret can't find the path in OpenBao. `kubectl --context homelab get externalsecrets -A` names it; store the keys with `make secret-set`.

## 4. Known limits · ~1.5 h

### Learn
An honest design lists its gaps. Today: backups sit on two disks in two machines, but both at home — no off-site copy; PostgreSQL and Kafka run one instance each, so the worker's reboot window is their downtime; one control plane, so its loss stops the API, Argo CD and CoreDNS until it's back; and alerts that matter when everything is down depend on an outside heartbeat ([[Homelab failure modes]]).

### Check
1. Rank: off-site backups, a second PostgreSQL instance, a second control plane. Justify the first.
> [!success]- Guidance
> Start from impact × likelihood: a fire, theft or power surge at home loses both servers *and* every backup — the highest impact, and the only one you can't recover from — so off-site backups usually come first; a second instance shortens downtime you can already survive.

**Milestone:** you can defend the homelab's security design and its gaps, and you have a method for any symptom.
