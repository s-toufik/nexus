---
type: concept
domain: Security
level: intermediate
tags: [concept, security, kubernetes]
updated: 2026-12-18
---

# Secrets management

> Where passwords, keys and tokens are created, stored, given to programs, rotated and revoked — without ever landing in git, logs, chat or a command line.

## Why it matters
Leaked secrets are one of the most common causes of breaches, usually by accident: committed to a repository, printed in a CI log, pasted in a ticket. A deliberate path for secrets makes the safe way the easy way.

## How it works
- **Lifecycle**: generate (random, long) → store (encrypted at rest, access-controlled) → deliver (env var or file, to the one program that needs it) → rotate → revoke.
- **Options**, from simple to heavy:
  - Kubernetes Secrets created out-of-band (a script);
  - **encrypted in git**: SOPS, Sealed Secrets — reviewable, rebuildable;
  - **external stores**: Vault, cloud secret managers, with External Secrets Operator syncing them in.
- **Rotation without downtime**: the consumer must reload — restart on change (Reloader), or re-read.
- **Scanning**: tools like gitleaks catch secrets before they're pushed.

## In our projects
- The [[Homelab]] uses an external store: [[OpenBao and External Secrets|OpenBao]] holds every credential, and External Secrets copies each one into the Kubernetes Secret its consumer reads ([[Homelab secrets]]).
- The cluster generates what it can: a `Password` generator and a `PushSecret` create each database, Kafka and Keycloak client password and push it once to OpenBao. You give only what comes from outside, with `make secret-set SECRET=<path> KEYS="…"`; `make secret-rotate` gives a key a new random value.
- k3s encrypts Secrets at rest; [[RBAC]] limits who reads them; OpenBao's policies give External Secrets `kv/*` and nothing else, and its audit log lands in Loki.
- **Reloader** restarts pods whose Secret changed; CloudNativePG re-applies role passwords from its `role-<consumer>` Secrets.

## Pitfalls we met
- A fresh cluster shows red until OpenBao is initialised and configured with `make openbao`: every `ExternalSecret` waits for the store.
- Losing the seal key and the recovery keys loses OpenBao. The recovery file goes to a password manager.
- Base64 isn't encryption ([[ConfigMap and Secret]]).

## Check yourself
1. Trace tasker-service's database password from its birth to the process. Where is it encrypted, where is it plain?
> [!success]- Answer
> The `postgres` chart's generator creates it in the cluster, and a `PushSecret` writes it once to OpenBao at `postgres/tasker-service`: encrypted in OpenBao's Raft storage. An `ExternalSecret` reads it back over HTTPS and writes the Secret `tasker-service-postgres`, encrypted at rest by k3s. The kubelet gets it from the API server over TLS and sets it as `DATABASE_PASSWORD` in the container: plain there, in that process's memory. The app connects to `postgres-rw` with `sslmode=require`. CloudNativePG reads the same value from `role-tasker-service` and sets the role's password, which PostgreSQL stores as a SCRAM hash.
2. Why generate passwords in the cluster rather than type them?
> [!success]- Answer
> Nobody ever sees them, they are random and long, and a rebuilt cluster can create its own. Only what an outside service hands you (an SMTP password, a Slack token) must be typed, and those go straight to OpenBao.

## Go further
- [OWASP secrets management cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html).
- [Kubernetes: good practices for Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/).
- [SOPS](https://github.com/getsops/sops), [External Secrets Operator](https://external-secrets.io/).
