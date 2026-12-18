---
type: concept
domain: Security
level: intermediate
tags: [concept, security]
updated: 2026-12-18
---

# OpenBao and External Secrets

> OpenBao is a secret store with policies, audit and backups; External Secrets is a Kubernetes operator that copies secrets from such a store into ordinary Kubernetes Secrets, and can push generated ones back.

## Why it matters
- **One source of truth for credentials**, with who-can-read-what policies and an audit log, instead of secrets scattered in values files and Secrets.
- **Apps stay simple.** They read a plain Kubernetes Secret, as environment variables or files, and never talk to the store.

## How it works
- **OpenBao** is the open-source fork of HashiCorp Vault. It stores data in engines (the key-value engine `kv`), lets clients sign in through auth methods (JWT, OIDC…), and grants access with **policies** on paths. Its storage is encrypted with a key that must be **unsealed** at start: by people with Shamir key shares, or automatically with a **seal** such as a static key.
- **External Secrets** reads from a **ClusterSecretStore** (how to reach and sign in to the store):
  - an **ExternalSecret** says "build Secret X from these paths, refresh every hour";
  - a **PushSecret** writes a Kubernetes Secret *into* the store;
  - a **Password generator** creates random values.
- **JWT auth with Kubernetes.** A pod's service account token is a JWT signed by the API server. OpenBao checks it against the cluster's public keys and maps it to a role and policy, so no static token is stored.

## In our projects
- [[Homelab secrets]]: OpenBao runs on the control plane with a static seal and a daily snapshot. External Secrets signs in with its service account (role `external-secrets`). The `postgres`, `kafka` and `keycloak` charts generate passwords and push them once. You give the rest with `make secret-set`.
- Administrators sign in to OpenBao through Keycloak (OIDC), and only the group `homelab-admins` gets in.

## Pitfalls we met
- **Pushing needs metadata rights.** A PushSecret also writes `kv/metadata/…`. A policy with only `read` on metadata answered 403.
- **Audit devices are configuration now.** OpenBao refuses to enable an audit device through its API; declare it in the server's configuration.
- **A store's status can stay stale** after the store becomes reachable. Touch the store or wait for its next check.

## Check yourself
1. Why push a generated password into the store instead of generating it in the store or keeping it only in Kubernetes?
> [!success]- Answer
> The cluster component that needs it (a database role, a Kafka user) is created in Kubernetes, so the password is born there. Pushing it once makes the store the source of truth: it is audited, backed up and rotated in one place, and every other consumer reads it from there.
2. What does an attacker get from an External Secrets service account token?
> [!success]- Answer
> A short OpenBao token with the policy `external-secrets`: read and write on `kv/*`, which is everything in the homelab's KV. That's why the token is the operator's alone, the operator runs in its own namespace, and Pod Security keeps other pods from mounting it.

## Go further
- [OpenBao documentation](https://openbao.org/docs/)
- [External Secrets Operator](https://external-secrets.io/latest/)
