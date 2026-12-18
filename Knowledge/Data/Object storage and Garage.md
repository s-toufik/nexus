---
type: concept
domain: Data
level: beginner
tags: [concept, data]
updated: 2026-12-18
---

# Object storage and Garage

> Object storage keeps files (objects) in buckets behind an HTTP API, usually the S3 API; Garage is a small S3-compatible store built to run on a few machines and copy each object to several of them.

## Why it matters
- **Backups need a place outside what they protect.** Databases, secret stores and Kubernetes itself can all write their backups to S3.
- **S3 is the common language.** CloudNativePG, k3s's etcd snapshots and rclone all speak it.

## How it works
- A **bucket** holds **objects** by key. Clients sign each request with an **access key** and **secret key**, and a key is granted rights on chosen buckets.
- **Garage** nodes form a cluster with a **layout**: each node's zone and capacity. With a **replication factor** of 2, every object is stored on two nodes. The RPC port carries replication, the S3 port serves clients, and the admin port gives health and metrics.
- **Path-style** addressing (`http://host/bucket/key`) suits a store without wildcard DNS.

## In our projects
- [[Homelab servers]] and [[Homelab data]]: Garage runs on both servers as a systemd service, with replication factor 2. The bucket `etcd` takes k3s snapshots, `postgres` takes CloudNativePG's WAL and base backups, and `openbao` takes the daily snapshots. Each has its own key. Clients use the node-local address `<internal-ip>:3900`.

## Pitfalls we met
- **Same machines, same fate.** Two copies at home don't survive a fire or a burglary. An off-site copy is still to do.
- **A key per consumer.** One shared key would let any backup job read or delete every other's backups.

## Check yourself
1. Why run Garage on the hosts instead of as a pod in the cluster?
> [!success]- Answer
> etcd snapshots must reach S3 even when the cluster is broken or not yet created, and a backup that lives inside the cluster disappears with it. On the hosts, Garage is up before k3s and survives a wiped cluster.
2. With replication factor 2 on two nodes, what happens to writes when one node is down?
> [!success]- Answer
> Garage needs a quorum of the replicas for writes: with two copies, one down node means writes wait or fail until it returns, depending on the consistency mode. Reads can still be served from the surviving copy. Backups scheduled during the outage fail and alert, and the next run catches up.

## Go further
- [Garage documentation](https://garagehq.deuxfleurs.fr/documentation/)
