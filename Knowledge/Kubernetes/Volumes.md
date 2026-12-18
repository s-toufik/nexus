---
type: concept
domain: Kubernetes
level: intermediate
tags: [concept, kubernetes, storage]
updated: 2026-12-18
---

# Volumes

> Storage that outlives a container. A pod asks for storage with a **PersistentVolumeClaim**; a **StorageClass** provisions a **PersistentVolume** to satisfy it. Other volume kinds mount config, scratch space or host folders.

## Why it matters
A container's own file system is thrown away when it restarts. Databases, Prometheus, model files need data that survives restarts, upgrades and even uninstalls — and you need to know where it physically is to back it up or recover it.

## How it works
| Kind | Lives | Use |
|---|---|---|
| `emptyDir` | As long as the pod | Scratch space, `/tmp` when the root FS is read-only |
| `configMap`, `secret` | Read-only projection | Config files ([[ConfigMap and Secret]]) |
| `persistentVolumeClaim` | Independent of the pod | Databases, durable data |
| `hostPath` | A folder on the node | Node access (sockets, `/proc`), host backups — powerful, use sparingly |

- **Claim → volume binding**: the PVC says "10 Gi, ReadWriteOnce"; the StorageClass' provisioner creates the volume.
- **Access modes**: `ReadWriteOnce` (one node), `ReadWriteMany` (many nodes, needs network storage).
- **Reclaim policy**: what happens to the data when the claim is deleted (`Delete` or `Retain`).

## In our projects
- Claims come from k3s' local-path provisioner: a folder under `/var/lib/rancher/k3s/storage/` on the node that runs the pod. PostgreSQL, Kafka and the apps' volumes are on the worker; OpenBao, Prometheus, Loki and Tempo on the control plane ([[Homelab cluster and network]]).
- The app chart's `persistence:` creates claims that Argo CD never deletes (`Delete=false`), and the data Applications have `keepOnDelete`, so removing an Application doesn't lose data ([[kube-charts]], [[Homelab deployment]]).
- `hostPath` is used where reading the host is the job: node-exporter mounts `/proc`, `/sys` and `/`; Alloy's log collector reads `/var/log/pods`. Both run in namespaces allowed `privileged` Pod Security.
- `emptyDir` gives `/tmp` to pods with a read-only root file system, nothing more: every store is on a claim.
- Backups don't live on volumes at all: they go to [[Object storage and Garage|Garage]], outside the cluster.

## Pitfalls we met
- Recreating a database on its old volume finds the old data — with old passwords inside.
- Local-path volumes have no size enforcement: "20 Gi" is a label; the disk is the real limit.
- A local-path volume pins its pod to the node it was created on. If that node is gone, so is the data: restore from Garage.

## Check yourself
1. Where is PostgreSQL's data, and what happens to it if you delete the `postgres` Application?
> [!success]- Answer
> In a folder under `/var/lib/rancher/k3s/storage/` on the worker, created by local-path for the claim of `postgres-1`. `postgres` has `keepOnDelete`, so the Application goes without its resources: the `Cluster`, its claim and the folder stay. The root Application recreates the Application, which adopts them.
2. Why is `hostPath` considered dangerous in shared clusters?
> [!success]- Answer
> A pod with `hostPath` reads and writes the node's own files: `/etc`, the container runtime's socket, other pods' data. In a shared cluster any team allowed to use it could take over the node. Pod Security `restricted` forbids it, which is why only `monitoring` and `telemetry` may use it here.

## Go further
- [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/), [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/).
- [local-path-provisioner](https://github.com/rancher/local-path-provisioner).
