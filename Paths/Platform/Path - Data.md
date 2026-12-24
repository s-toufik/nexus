---
type: path
track: Platform
time: ~9 h
projects: ["[[Homelab]]", "[[Homelab UI]]", "[[Agent runtime]]"]
tags: [path]
updated: 2026-12-24
---

# Path - Data

> **Goal:** know where every byte lives, who may read it, how the schema changes, and how to get it back.
> **Time:** ~9 h.
> **Before:** [[Path - Containers and Kubernetes]]. **Then:** [[Path - Seeing inside]]. **All paths:** [[Paths]]

## Principles → projects
| Principle | Where it lives in our projects |
|---|---|
| One database and one role per app | the apps registry's `database: true` → CloudNativePG's managed roles and `Database` objects |
| Least privilege for readers | the role `mcp`: `pg_read_all_data`, for the PostgreSQL MCP server |
| Authorisation in the domain | tasker-service's `AccessPolicy`: who sees, runs and stops which workflow |
| Versioned schema changes | `pycraftcore-migrate`, files `001_…sql`, a `PreSync` Job per app |
| Documents inside a relational database | `jsonb`: the agent's checkpoints, Kitchen's recipe versions |
| An event log with per-app rights | Strimzi Kafka; one SCRAM user and its ACLs per app |
| Backups you have restored | Barman Cloud: continuous WAL and a daily base backup, to Garage on both servers |

## Warm-up (optional, from the paths before)
1. Why is PostgreSQL run by an operator rather than a plain StatefulSet?
> [!success]- Answer
> The operator knows how to operate it: roles, passwords, failover, backups and restores — reconciled from a declared `Cluster` object.

## 1. Roles and privileges · ~2 h

### Learn
**Definitions**
- **Role** — PostgreSQL's user *and* group concept; `LOGIN` roles can connect ([[PostgreSQL roles and privileges]]).
- **Privilege** — a right on an object: `CONNECT` on a database, `USAGE` on a schema, `SELECT/INSERT/UPDATE/DELETE` on a table.
- **Membership** — a role can be granted another and use its rights.
- **Owner** — the role that owns an object; can do anything to it.
- **Predefined roles** — `pg_read_all_data` (read every table), `pg_monitor` (read the statistics views).

**How it works**
The `postgres` chart reads the apps registry. Every app with `database: true` becomes a **consumer**: a login role and a database it owns, both named after the app with underscores. The chart generates each password into OpenBao; CloudNativePG keeps the roles as declared ([[Homelab data]]).

**Example from our projects** — the managed roles (`gitops/local/postgres/templates/cluster.yaml`, excerpt) and the extra consumers (`gitops/local/postgres/values.yaml`, excerpt):
```text
managed:
  roles:
    {{- range $consumers }}
    - name: {{ .name | replace "-" "_" }}
      ensure: present
      login: true
      passwordSecret:
        name: role-{{ .name }}
    {{- end }}
```
```yaml
databases:
  - name: keycloak
    namespace: identity
  - name: mcp
    namespace: llm
    connectTo: kitchen_atelier
    inRoles:
      - pg_read_all_data
      - pg_monitor
```
1. `tasker-service` becomes the role `tasker_service`, owner of the database `tasker_service`, and nothing else.
2. `mcp` reads, never writes: the PostgreSQL MCP server, which agents use, gets read rights and statistics only.
3. Every password lives in OpenBao and reaches the app as `<app>-postgres`; nobody types one.

**Common mistake** — every app using the owner of everything, or `postgres`: one leaked password exposes all the data.

### Do
1. 👀 `kubectl --context homelab -n databases exec -it postgres-1 -c postgres -- psql -c '\l'` → one database per app, plus `keycloak`.
2. 👀 `kubectl --context homelab -n databases exec -it postgres-1 -c postgres -- psql -c '\du'` → one login role per consumer; `mcp` member of `pg_read_all_data`.

### Check
1. A bug in kitchen-atelier runs `DROP TABLE` on the wrong name. What can it reach?
> [!success]- Answer
> Only what `kitchen_atelier` owns: its own database. Every other app's database belongs to another role, and kitchen-atelier's password can't connect as them.

## 2. Who may see which row · ~2 h

### Learn
**Definitions**
- **Authorisation** — deciding what a known person may do; the token says who they are, the app decides the rest ([[Access tokens and resource servers]]).
- **Domain rule** — a business rule in the app's domain layer, tested without a database ([[Hexagonal architecture]]).
- **Row-level security (RLS)** — the same kind of rule written as database policies ([[Row-level security]]); an alternative we don't use today.

**How it works**
```text
token ─► BearerTokenMiddleware: valid, audience, role app:tasker ─► Requester(user, roles, groups)
      ─► use case ─► WorkflowAccess.seen(requester, id) ─► AccessPolicy.sees(requester, workflow.owner)
      ─► repository: owner-filtered queries
```
Every row an app writes carries its owner, taken from the token (`owner`), never from the request body.

**Example from our projects** — tasker-service's rule (`src/tasker_service/domain/service/access_policy.py`, excerpt):
```python
def is_admin(self, requester: Requester) -> bool:
    return self.admin_group in requester.groups

def sees(self, requester: Requester, owner: str) -> bool:
    return requester.user == owner or self.is_admin(requester)

def ensure_owner(self, requester: Requester, owner: str) -> None:
    if requester.user != owner:
        raise AccessDeniedException("Only its owner changes or runs it")
```
1. The role opens the app; the group `homelab-admins` sees and stops every owner's workflows.
2. Only the owner changes or runs a workflow, admins included: an admin may stop a runaway run, not act as you.
3. A workflow someone may not see answers "not found" (`WorkflowAccess.seen`), so its existence doesn't leak.
4. The rule is plain Python: its tests need no database and no token.

**Common mistake** — taking the owner from the request body (`{"owner": "alice"}`): anyone could write or read under someone else's name. The owner always comes from the verified token.

### Do
1. 👀 In tasker-service: read `AccessPolicy`, then `WorkflowAccess` in `application/service/`, and find where the use cases call it.
2. 👀 `kubectl --context homelab -n databases exec -it postgres-1 -c postgres -- psql -d tasker_service -c '\d tasker.workflows'` → `owner`, not null.

### Check
1. When would RLS be the better tool than a domain rule?
> [!success]- Answer
> When several programs reach the same tables with their own credentials, so no single app sees every query: the database is then the only place every access passes. Here each database has exactly one app, so the rule lives where it can be read and tested with the rest of the domain.

## 3. Changing the schema · ~1 h

### Learn
**Definitions**
- **Migration** — a versioned SQL file with `-- migrate:up` and `-- migrate:down` ([[Database migrations]]).
- **`pycraftcore-migrate`** — applies pending files in order inside a transaction each, records them in `public.schema_migrations`, and holds an advisory lock so two runs never overlap.
- **PreSync hook** — a Job Argo CD runs before the rest of a sync; if it fails, the sync stops.

**How it works** — each app ships its `migrations/` folder in its image. Its chart renders a `<app>-migrations` Job as a `PreSync` hook, so the schema changes before the new pods start, and a failure leaves the old version running.

**Example from our projects** — tasker-service's `devops/helm/values.yml` (excerpt), and the hook in the app chart (`charts/app/templates/migrations.yaml`, excerpt):
```yaml
migrations:
  command:
    - pycraftcore-migrate
    - /app/migrations
```
```yaml
metadata:
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
```

**Common mistake** — editing an applied migration: it never runs again, so databases diverge. Write a new one.

### Do
1. 👀 `kubectl --context homelab -n databases exec -it postgres-1 -c postgres -- psql -d tasker_service -c 'SELECT * FROM public.schema_migrations'` → the applied versions.
2. 👀 `kubectl --context homelab -n apps get jobs` → the last `<app>-migrations` Jobs, `Complete`.

## 4. Documents and events · ~1.5 h

### Learn
**Definitions**
- **`jsonb`** — a PostgreSQL column holding a JSON document, indexable and queryable; [[MongoDB]] compares it with a document database.
- **Topic / partition / offset / consumer group** — Kafka's log, its shards, a position in it, readers sharing the work ([[Kafka]]).
- **SCRAM** — a password mechanism where the password never crosses the wire.
- **ACL** — which user may read or write which topic, and join which group.

**How it works**
Data that is read and written whole lives in `jsonb` next to the relational rows: one database, one backup, one transaction. Events between services go through Kafka, with one user per app holding exactly the rights its registry entry names.

**Example from our projects** — notification-service's Kafka rights (`gitops/values.yaml`, excerpt) and what the `kafka` chart makes of them (`gitops/local/kafka/templates/users.yaml`, excerpt):
```yaml
notification-service:
  kafka:
    read:
      - notifications
    write:
      - notifications.dlq
    groups:
      - notification-service
```
```text
{{- range .read }}
- resource:
    type: topic
    name: {{ . }}
    patternType: literal
  operations: [Read, Describe]
{{- end }}
```
The app reads `notifications`, writes only its dead-letter topic, and can't touch any other topic.

**Common mistake** — one shared Kafka user for every app: any service could read any other's events, or write into a topic it doesn't own.

### Do
1. 👀 `kubectl --context homelab -n kafka get kafkatopics,kafkausers`.
2. 👀 `make kafka-consume TOPIC=notifications APP=notification-service` → the last notifications, read as that app.

### Check
1. Why are the agent's conversations in PostgreSQL, when a checkpoint is a document?
> [!success]- Answer
> A `jsonb` column holds the document as well as a document store would, and the conversation's other data (owner, title, times) is relational and queried by owner. One PostgreSQL means one backup, one restore and one set of credentials instead of two systems.

## 5. Getting it back · ~2 h

### Learn
**Definitions**
- **Base backup** — a full copy of the database files; **WAL** — the log of every change since, archived continuously.
- **Point-in-time recovery** — a base backup plus WAL replayed up to a chosen moment.
- **RPO** — how much you may lose; **RTO** — how long to recover; **3-2-1** — 3 copies, 2 media, 1 off-site ([[Backups and restores]]).

**How it works**
CloudNativePG's Barman Cloud plugin archives WAL as it's written and takes a base backup daily at 03:00, to the `postgres` bucket in Garage; Garage keeps the bucket on both servers. A restore bootstraps a new `Cluster` from the bucket ([[Homelab - Back up and restore#3. Restore PostgreSQL]]).

**Example from our projects** — the restore settings of the `postgres` chart (`gitops/local/postgres/values.yaml`, the shape you set during a restore):
```yaml
backup:
  serverName: <new folder>
restore:
  enabled: true
  serverName: <folder>
  backupID: "<ID>"
```
A restored cluster writes to a new folder: archiving over the WAL it came from would mix two histories, so the chart refuses the same name twice.

**Common mistake** — never testing a restore. A backup you haven't restored is a hope.

### Do
1. 👀 `kubectl --context homelab -n databases get backups` → one `completed` per day.
2. 👀 `kubectl --context homelab -n databases get scheduledbackups` → the daily schedule, `0 0 3 * * *`.
3. ✋ On a test cluster only, or during a planned window: follow [[Homelab - Back up and restore#3. Restore PostgreSQL]] to a `targetTime`, then check a table you changed after it.

### Check
1. Our RPO and RTO, and what's missing from 3-2-1?
> [!success]- Answer
> RPO: the WAL not yet archived, minutes at most. RTO: the time to bootstrap a new cluster from the bucket and replay WAL, tens of minutes. The backups sit on two disks in two machines, but both are at home: no off-site copy.

**Milestone:** you can say where any piece of data lives, who can read it, how its schema changes, and how to restore it. Deep dive: [[Homelab data]].
