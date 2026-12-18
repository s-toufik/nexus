---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Reset the homelab

> Wipe the cluster and build it again, with the Tailscale side cleaned up first.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. Clean the tailnet side
1. Stop Argo CD's controller: `kubectl --context homelab -n argocd scale statefulset argo-cd-argocd-application-controller --replicas 0`
2. Delete the Ingresses: `kubectl --context homelab delete ingress -A --all`
3. Delete the proxy groups: `kubectl --context homelab delete proxygroups --all`
4. Check: the Services are gone from the Tailscale admin console.

## 2. Wipe the servers
1. On every server: `ssh root@<server>.<tailnet> 'systemctl disable --now k3s && systemctl reboot'`
2. Then: `ssh root@<server>.<tailnet> 'rm -rf /var/lib/rancher/k3s /etc/rancher/k3s /var/lib/kubelet /var/lib/cni /run/flannel /run/k3s'`
3. On the Mac: `kubectl config delete-context homelab`

## 3. Build it again
1. Follow [[Homelab - Build the homelab from zero]] from part 2. OpenBao starts empty: you'll store your secrets again.

## If it goes wrong
- A Service lingers in the admin console: delete it there, with its proxy devices.

## Why it works
- [[Homelab gateway and sign-in]] — the operator owns the Services it creates.
