---
type: concept
domain: Kubernetes
level: beginner
tags: [concept, kubernetes]
updated: 2026-12-18
---

# ConfigMap and Secret

> Configuration kept outside the image: a **ConfigMap** holds plain settings and files, a **Secret** holds passwords and keys. Pods read them as environment variables or mounted files.

## Why it matters
The same image should run anywhere; only its configuration changes ([12-factor config](https://12factor.net/config)). Keeping config in Kubernetes objects means you can change it without rebuilding, and keep secrets out of images and git.

## How it works
- Both are key → value maps. Mounted as a volume, each key becomes a file; as env, `valueFrom.configMapKeyRef` / `secretKeyRef`.
- **Secrets are base64-encoded, not encrypted** by default — base64 is just a text encoding. Protection comes from: encryption at rest (k3s `secrets-encryption`), [[RBAC]] limiting who can read them, and not mounting them where they're not needed.
- **Changes don't restart pods.** Mounted files update after a delay; env variables never do until the pod restarts. Hence tools like Reloader, or a checksum annotation on the pod template.
- Secret types: `Opaque` (anything), `kubernetes.io/basic-auth` (`username`, `password`), `kubernetes.io/tls`, …

## In our projects
- **ConfigMaps** come from charts in git: the Keycloak realm (`realm.yaml`, imported by the `keycloak-realm` Job, which carries the realm's checksum so a change re-runs it), llama-swap's model list, the CoreDNS forward for the tailnet in `coredns-custom` ([[Homelab deployment]]).
- **Secrets** are never in git. External Secrets writes them from [[OpenBao and External Secrets|OpenBao]]: `<app>-postgres`, `<app>-kafka`, `<app>-oidc`, `<app>-secrets`. The app chart turns every key of them into environment variables ([[Homelab secrets]], [[kube-charts]]).
- Every app Deployment carries `reloader.stakater.com/auto: "true"`, so Reloader restarts it when one of its Secrets or ConfigMaps changes. See [[Secrets management]].
- A missing Secret or key → pod `CreateContainerConfigError`.

## Pitfalls we met
- `kubectl get secret x -o yaml` shows values base64-encoded: anyone who can read Secrets can read the passwords. Read them from OpenBao instead, where each read is audited, and keep any output out of chats and git.

## Check yourself
1. Is a Kubernetes Secret encrypted? Where, and against whom?
> [!success]- Answer
> Not by default: base64 is an encoding, not encryption. With k3s' `secrets-encryption` it's encrypted at rest in the datastore, which protects against someone reading the database or its backups. Anyone allowed by RBAC to read Secrets through the API still gets the values in clear.
2. You change a ConfigMap read as env variables. When does the app see the new value?
> [!success]- Answer
> Only when the pod restarts: env variables are read once at start. Here Reloader, or a checksum annotation in the pod template, restarts the pod for you.

## Go further
- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/), [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/).
- [Good practices for Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/).
