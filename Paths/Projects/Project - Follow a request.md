---
type: path
track: Projects
time: ~3 h
projects: ["[[Homelab]]"]
tags: [path, project]
updated: 2026-12-20
---

# Project - Follow a request

> **Goal:** follow one request from your phone to a pod and back, naming every layer, without notes. Then explain it to someone (or to a recording of yourself).
> **Before:** [[Path - Networks you can reason about]] · [[Path - Containers and Kubernetes]]. **Then:** [[Project - Ship and investigate]]. **All paths:** [[Paths]]

## The task
On a blank page (Excalidraw or paper), draw what happens when you open `https://homelab.<tailnet>/kitchen/recipes` on your phone, already signed in. Include:
1. The name lookup on the phone: who answers it, and the address it returns.
2. The TCP connection: which IP and port, through which network.
3. The TLS handshake: who presents which certificate, where it came from.
4. Which pod accepts the connection (hint: a proxy group), and how it picks the backend from the Ingress `portal`.
5. The Service and pod that serve the page's files, and how the Service picks the pod.
6. The page's API call that follows (`/api/kitchen/v1/recipes`): the header it carries, where it was obtained, and which pod answers.
7. What kitchen-atelier checks before it reads PostgreSQL, and where it gets Keycloak's keys.

## Check your drawing
Compare with [[Homelab gateway and sign-in]] (*How an Ingress becomes an address*, *The portal*, *Signing in*) and [[Homelab UI structure]]. For each layer you missed, reread its note.

## Prove it on the cluster
- `kubectl --context homelab -n apps get ingress portal -o yaml` → the paths you drew, one per app.
- `kubectl --context homelab -n apps get endpointslices -l kubernetes.io/service-name=homelab-ui` → the pod IP you drew.
- `kubectl --context homelab -n apps logs deploy/kitchen-atelier --tail=20` while you reload the page → your request in the app's log.
- In Grafana, Explore, Tempo: the trace of that request, from the app to PostgreSQL.

## Reward
You now hold the mental model senior engineers use for every "it doesn't load" bug: name → address → port → TLS → proxy → route → Service → pod → token → data. Write one paragraph about what surprised you in a [[Log]] entry.
