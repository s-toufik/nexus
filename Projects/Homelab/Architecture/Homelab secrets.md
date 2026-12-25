---
type: architecture
project: "[[Homelab]]"
order: 4
tags: [homelab, architecture, security]
updated: 2026-12-25
---

# Homelab secrets

> Every credential has one home: OpenBao on the control plane. The cluster generates the passwords it can, External Secrets copies them into the Kubernetes Secrets each pod reads, and you give only what comes from outside.

Previous: [[Homelab deployment]] · Next: [[Homelab gateway and sign-in]]

**Do it:** [[Homelab - Manage secrets]] · [[Homelab - Build the homelab from zero]] · [[Homelab - Back up and restore]]

## The flow
![[Homelab - Secrets from OpenBao to a pod.excalidraw]]

```text
 generated in the cluster                         given by you
 Password generator + PushSecret                  make secret-set
            │ push once (IfNotExists)                   │
            ▼                                           ▼
     ┌──────────────────── OpenBao kv/<path> ──────────────────────┐
     │ policies · jwt login · audit log · static seal · snapshots  │
     └─────────────────────────────────────────────────────────────┘
            │ ClusterSecretStore "openbao" (jwt, role external-secrets)
            ▼
     ExternalSecret ──► Kubernetes Secret ──► pod   (Reloader restarts it on change)
```

The pieces are explained in [[OpenBao and External Secrets]] and [[Secrets management]].

## Where each secret lives
| Path | Holds | Written by | Read into |
|---|---|---|---|
| `postgres/<consumer>` | database password | the `postgres` chart | `role-<consumer>` for CloudNativePG, `<app>-postgres` for the app |
| `kafka/<app>` | SCRAM password | the `kafka` chart | the KafkaUser, `<app>-kafka` |
| `oidc/<client>` | Keycloak client secret, for each client that is not public (not Argo CD's) | the `keycloak` chart | Keycloak's realm, and `<app>-oidc` or the platform tool |
| `keycloak/admin`, `grafana/admin` | bootstrap administrators | their charts | Keycloak, Grafana |
| `garage/cnpg`, `garage/openbao` | Garage keys of the backups | `make openbao` | the backup jobs |
| `alerting` | SMTP, Slack, heartbeat | you | Alertmanager's configuration |
| `apps/<name>` | an app's outside credentials | you | `<name>-secrets` |
| `llm-gateway` | the providers' keys (`NVIDIA_API_KEY`, `GROQ_API_KEY`, `GEMINI_API_KEY`) | you | `agent-llm-keys` |
| `apps/agent-llm` | agent-llm's master key and admin UI password | the `agent-llm-keys` chart | `agent-llm-keys` |
| `apps/llm-client`, `open-webui/llm-client` | each client's key to agent-llm, starting with `sk-` | the `agent-llm-keys` chart | `llm-client-secrets`, `open-webui-llm-client`, `agent-llm-keys` |
| `mcp/grafana` | a Grafana service account token | you | the Grafana MCP server |

A generated password is pushed once and never overwritten by the cluster. From then on OpenBao is the source of truth, and rotating means changing it there.

## OpenBao itself
| Concern | How |
|---|---|
| Storage | Raft on a volume on the control plane |
| Unseal | a static seal key in the Secret `openbao-seal`, created by `make bootstrap`; OpenBao unseals itself on every start |
| First setup | `make openbao` initialises once and writes the recovery keys and root token to `~/.homelab/openbao-init.json`, which you move to a password manager |
| Configuration | `make openbao` (Ansible, against `https://bao.<tailnet>`): KV engine `kv`, policies, `jwt` auth for the cluster, Garage keys, then Keycloak sign-in once Keycloak runs |
| Who signs in | External Secrets (role `external-secrets`), the snapshot job (role `snapshot`), and administrators through Keycloak (group `homelab-admins`) |
| Audit | declared in its configuration, to standard output, so it lands in Loki |
| Backup | a daily Raft snapshot to Garage, kept 30 days |

The policy `external-secrets` allows create, read and update on `kv/data/*`, plus create, read, update and list on `kv/metadata/*`. External Secrets writes metadata when it pushes a generated password.

## How the cluster signs in
External Secrets presents its service account token, a JWT signed by the API server. OpenBao's `jwt` auth checks it against the cluster's public keys and issues a short OpenBao token with the policy `external-secrets`. No static OpenBao token lives in the cluster.

## Edge cases
- **A fresh cluster shows red until OpenBao is configured.** The secret store reports "unable to create client" until `make openbao` has run, and its status can stay stale. Annotate the store, or wait for its next check.
- **A failed push waits for its next refresh.** After you fix a policy, force a sync with the `force-sync` annotation instead of waiting up to an hour.
- **OpenBao no longer accepts audit devices through its API.** They are declared in its configuration file.
- **Losing `openbao-seal` and the recovery keys loses OpenBao.** Keep the recovery file in a password manager. The snapshots in Garage are only usable with the seal key.

## Check yourself
1. Why is a generated password pushed with `IfNotExists` rather than overwritten on every refresh?
> [!success]- Answer
> So OpenBao stays the source of truth. If the cluster overwrote it every hour, a rotation done in OpenBao would be undone, and a rebuilt generator would change every password at once. Pushed once, the value only changes when someone rotates it.
2. Why does OpenBao use a static seal and not Shamir keys typed by hand?
> [!success]- Answer
> A homelab reboots on its own: updates, the watchdog, power cuts. With Shamir keys, every reboot would leave OpenBao sealed, and every secret consumer would fail until someone typed three keys. A static seal key unseals it automatically. The key is protected like the data it opens, in a Secret encrypted in etcd.
3. An app's `CreateContainerConfigError` names `agent-runtime-secrets`. Where do you look, and what do you do?
> [!success]- Answer
> `kubectl get externalsecret agent-runtime-secrets -n apps` shows why it can't sync: usually the path `apps/agent-runtime` doesn't exist in OpenBao. Store it with `make secret-set SECRET=apps/agent-runtime KEYS="…"`, then force-sync. The Secret appears and the pod starts.

## Go further
- [OpenBao: static seal](https://openbao.org/docs/configuration/seal/static/)
- [OpenBao: JWT auth with Kubernetes](https://openbao.org/docs/auth/jwt/oidc-providers/kubernetes/)
- [External Secrets: PushSecret](https://external-secrets.io/latest/api/pushsecret/)
