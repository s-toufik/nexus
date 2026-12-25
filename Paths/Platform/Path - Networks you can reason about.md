---
type: path
track: Platform
time: ~7 h
projects: ["[[Homelab]]"]
tags: [path]
updated: 2026-12-25
---

# Path - Networks you can reason about

> **Goal:** follow a request from your browser to an app on the homelab — addresses, names, HTTP, encryption, and what's allowed through — and reason about any "it doesn't connect".
> **Time:** ~7 h.
> **Before:** [[Path - Linux, Git and the servers]]. **Then:** [[Path - Containers and Kubernetes]] · [[Path - The front door]]. **All paths:** [[Paths]]

## Principles → projects
| Principle | Where it lives in our projects |
|---|---|
| Address ranges (CIDR) | Tailscale `100.64/10`, pods `10.42/16` (one `/24` per node), Services `10.43/16`, `internal0` `<internal-ip>/32` |
| DNS, split horizon | MagicDNS for devices; CoreDNS for pods, which forwards `<tailnet>` to Tailscale |
| HTTP semantics | 200/401/403/421/503 you'll meet on the homelab; `/v1/api2a` |
| TLS and certificates | the Tailscale operator's ingress proxies, with Tailscale-issued certificates |
| A private network, a host firewall | Tailscale grants by tag; nftables drops the rest; nothing published on the LAN |

## Warm-up (optional, from the paths before)
1. Who can read `/etc/rancher/k3s/k3s.yaml` on the control plane?
> [!success]- Answer
> root only: k3s writes it with mode `0600` (`write-kubeconfig-mode`). From your Mac, `kubectl` goes through the Tailscale operator instead.

## 1. Addresses and ranges · ~1 h

### Learn
**Definitions**
- **IPv4 address** — 32 bits written as four numbers, `100.101.102.103`.
- **CIDR** — `address/prefix`: the first *prefix* bits are fixed. `/32` = one address, `/24` = 256, `/16` = 65 536, `/10` = 4 194 304.
- **Private ranges** — `10/8`, `172.16/12`, `192.168/16` (RFC 1918), `100.64/10` (carrier-grade NAT, used by Tailscale), `169.254/16` (link-local, cloud metadata).
- **Interface** — a network attachment with its addresses (`eth0`, `wlan0`, `tailscale0`, `flannel.1`, `cni0`), real or virtual. A **dummy** interface is virtual and always up: an address with no cable.

**How it works**
A packet's destination address picks the route and the interface. Each server has a Tailscale address, and k3s uses it as the **node address**: the servers talk to each other only over the tailnet. Inside the cluster there are two virtual ranges: **pod IPs** (each node hands its pods addresses from its own `/24`) and **Service IPs** (stable virtual addresses that forward to pods).

**Example from our projects** — the k3s configuration Ansible writes on every node (`ansible/roles/k3s/templates/config.yaml.j2`, excerpt), and the dummy interface that gives each node the same private address for its local Garage (`ansible/roles/base/templates/internal.network.j2`):
```yaml
node-ip: <tailscale-ip>
flannel-iface: tailscale0
```
```ini
[Network]
Address=<internal-ip>/32
ConfigureWithoutCarrier=yes
```
`/32` is exactly one address, on purpose: every node answers it for itself, so `<internal-ip>:3900` always reaches the Garage on the same node ([[Homelab servers]]).

**Common mistake** — writing `100.64.0.0/16` for Tailscale: it covers only 65 536 of the 4 M addresses Tailscale may use.

### Do
1. 👀 On a server: `ip -4 -br addr` → name each address: LAN, `tailscale0`, `flannel.1`, `cni0`, `internal0`.
2. 👀 `kubectl --context homelab get pods -A -o wide | head` → pod IPs `10.42.0.…` on one node, `10.42.1.…` on the other; `kubectl --context homelab get svc -A | head` → Service IPs `10.43.…`.
3. Use [cidr.xyz](https://cidr.xyz/) on `100.64.0.0/10`.

### Check
1. Is `100.127.255.254` a Tailscale address? `100.128.0.1`?
> [!success]- Answer
> `100.64.0.0/10` spans `100.64.0.0`–`100.127.255.255`: yes for the first, no for the second.
2. Two pods have `10.42.0.17` and `10.42.1.9`. Are they on the same node?
> [!success]- Answer
> No: each node owns one `/24` of `10.42/16`, and the third number differs. Traffic between them leaves through `flannel.1` and crosses the tailnet.

**You can now:** read any address or range on the homelab. Deep dive: [[IP addresses and CIDR]].

## 2. Names · ~1.5 h

### Learn
**Definitions**
- **DNS** — turns names into addresses; a **resolver** asks on your behalf, answers are cached for their **TTL** ([[DNS]]).
- **Record** — `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias)…
- **Search domain** — suffixes tried for short names: in a pod of `identity`, `keycloak` → `keycloak.identity.svc.cluster.local`.
- **Split horizon** — the same name answered differently, or only, depending on who asks.

**How it works**
Two resolvers answer for the homelab. **MagicDNS** on your devices knows the tailnet: `homelab.<tailnet>` → the Tailscale address of the ingress proxy that serves it. **CoreDNS** in the cluster knows Service names (`<service>.<namespace>.svc.cluster.local` → a Service IP), forwards the zone `<tailnet>` to Tailscale's resolver on its node, and sends anything else to the node's upstream resolver.

**Example from our projects** — the forward, deployed with the Tailscale proxy groups (`gitops/local/tailscale-config/templates/proxygroups.yaml`, excerpt):
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns-custom
  namespace: kube-system
data:
  tailnet.server: |
    <tailnet>:53 {
        errors
        cache 30
        forward . <tailscale-resolver>
    }
```
`<tailscale-resolver>` is MagicDNS's fixed address, answered by `tailscaled` on every node. So Grafana, Argo CD and OpenBao reach Keycloak at the *same* `https://keycloak.<tailnet>` as browsers, and the tokens' issuer matches the name everyone uses.

**Common mistake** — expecting a pod to resolve a tailnet name without the forward. CoreDNS would ask the upstream resolver, which has never heard of `<tailnet>`: `NXDOMAIN`, and sign-in discovery fails in every platform tool at once.

### Do
1. 👀 On your Mac: `dig +short homelab.<tailnet>` → a `100.x.y.z` address.
2. 👀 `kubectl --context homelab run dns-test --rm -it --restart=Never --image=busybox:1.37 -- nslookup keycloak.identity.svc.cluster.local` → a `10.43.x.x`; the same with `keycloak.<tailnet>` → a `100.x.y.z`.
3. 👀 `kubectl --context homelab -n kube-system get configmap coredns-custom -o yaml`.

### Check
1. A pod and your Mac both look up `keycloak.<tailnet>`, then `keycloak.identity.svc.cluster.local`. What does each get?
> [!success]- Answer
> The tailnet name gives both the same Tailscale address: your Mac through its own MagicDNS, the pod through CoreDNS's forward to its node's `tailscaled`. The cluster name answers only in the pod: it exists in CoreDNS alone, so your Mac gets `NXDOMAIN`.

**You can now:** say who answers a name, from where. Deep dive: [[CoreDNS]].

## 3. HTTP, by hand · ~1.5 h

### Learn
**Definitions**
- **Request** — method (GET, POST…), path, headers, optional body. **Response** — status code, headers, optional body ([[HTTP]]).
- **Status classes** — 2xx success, 3xx redirect, 4xx your request is wrong, 5xx the server failed.
- **Header** — a `Name: value` line: `Host`, `Authorization`, `Content-Type`, `Accept`…

**How it works**
The ingress proxy picks the Ingress by name, then the route by path: on `homelab.<tailnet>`, `/` goes to homelab-ui and `/api/<app>` to that app. The app itself decides who may do what, from the `Authorization` header ([[Access tokens and resource servers]]).

**Example from our projects** — the codes you'll meet and what they mean here:
| Code | When | Why |
|---|---|---|
| 3xx | `http://…` on port 80 | the ingress redirects to HTTPS |
| 200 | `GET /` signed out | static files; the page itself sends you to Keycloak |
| 401 | `GET /api/agents/supervisor/v1/agents` without a token | APIs never redirect: no token, no answer |
| 403 | a valid token without the app's role | `APP_REQUIRED_ROLE` |
| 404 | a path the app doesn't have | |
| 421 | wrong `Host` at the toolbox | DNS-rebinding guard |
| 503 | `/actuator/health/readiness` before the app is ready | not ready yet |

**Common mistake** — reading only the status line. `curl -v` shows the request you *really* sent (headers included), which is usually where the bug is.

### Do (from your Mac)
1. 👀 `curl -s -o /dev/null -w '%{http_code}\n' https://homelab.<tailnet>/` → `200`.
2. 👀 `curl -s -o /dev/null -w '%{http_code}\n' https://homelab.<tailnet>/api/agents/supervisor/v1/agents` → `401`.
3. 👀 With a token ([[Agent runtime - Call the API#Get a token]]): `curl -s -H "Authorization: Bearer $TOKEN" https://homelab.<tailnet>/api/agents/supervisor/v1/agents | jq` → the agent's models.
4. 👀 `curl -sv https://homelab.<tailnet>/api/agents/supervisor/actuator/health/readiness 2>&1 | head -30` → every line of the exchange, TLS included.

### Check
1. Why does `/` answer 200 signed out, but `/api/…` 401?
> [!success]- Answer
> `/` is the page's static files: anyone on the tailnet may load them, and the page's own code sends you to Keycloak. `/api/…` is called by the page's `fetch()`; each call must carry a token, and a 401 lets the page react, where a redirect would hand JavaScript an HTML page.

**You can now:** read any HTTP exchange and explain its status. Deep dives: [[HTTP]] · [[REST APIs and OpenAPI]].

## 4. Encryption and trust · ~1 h

### Learn
**Definitions**
- **TLS** — encrypts a connection and proves the server's identity with a **certificate** ([[TLS and certificates]]).
- **Certificate** — a public key plus names (SAN) and dates, signed by a **CA** your device trusts.
- **SNI** — the name the client asks for in the handshake, so one address can serve several names.
- **Termination** — where TLS is decrypted: here, the ingress proxy. Behind it, traffic is plain HTTP inside the cluster.
- **WireGuard** — the encrypted tunnel under every tailnet hop, between devices that know each other's keys ([[Tailscale]]).

**How it works**
Every address is a **Tailscale Service** served by the operator's `ingress` proxy group ([[Tailscale Kubernetes operator]]). Tailscale obtains a Let's Encrypt certificate for `<name>.<tailnet>`; the proxy presents it, decrypts, and forwards plain HTTP to the Service on port 80. Between the servers, that plain HTTP still travels encrypted: flannel's VXLAN rides `tailscale0`, inside WireGuard.

**Example from our projects** — the shared Ingress template every chart uses (`gitops/local/lib/templates`, `lib.ingress`, excerpt):
```yaml
metadata:
  annotations:
    tailscale.com/proxy-group: ingress
    tailscale.com/tags: tag:k8s-ingress
    tailscale.com/http-redirect: "true"
spec:
  ingressClassName: tailscale
  tls:
    - hosts:
        - <name>.<tailnet>
```
The tag lets the tailnet policy approve the Service; the HTTP redirect lets the proxy advertise it before the certificate exists ([[Homelab gateway and sign-in]]).

**Common mistake** — leaving out `http-redirect`. In HTTPS-only mode the proxy waits for the certificate before advertising the Service, and the certificate waits for the Service to be approved, which needs it advertised: the address stays "waiting for approval" forever. The other classic: HTTPS certificates left off in the Tailscale admin console.

### Do
👀 `openssl s_client -connect homelab.<tailnet>:443 -servername homelab.<tailnet> </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates` → `homelab.<tailnet>`, Let's Encrypt, ~90 days.

### Check
1. Where is TLS terminated for Grafana, and is the hop from the proxy to Grafana encrypted?
> [!success]- Answer
> At the `ingress` proxy. The hop to Grafana is plain HTTP; both run on the control plane, so it never leaves the node. A hop to a pod on the worker crosses the tailnet inside WireGuard.
2. The certificate's subject is `homelab.<tailnet>`, but `curl https://<tailscale-ip>/` fails. Why?
> [!success]- Answer
> The client checks that the name it asked for is in the certificate. The certificate names `homelab.<tailnet>`, not an address, so the check fails: `curl` refuses the connection, as a browser would warn.

## 5. What's allowed in · ~1.5 h

### Learn
**Definitions**
- **Tailscale** — a WireGuard mesh between your devices; addresses in `100.64/10`, names via MagicDNS ([[Tailscale]]).
- **Tag and grant** — a **tag** names a kind of device (`tag:server`, `tag:k8s-ingress`); a **grant** in the tailnet policy says which source may reach which destination on which ports. Anything not granted is denied.
- **Host firewall** — rules on the machine itself (nftables) ([[Firewall and nftables]]).
- **hostPort** — a pod port published on the node itself ([[hostPort and hostNetwork]]); the homelab uses none.

**How it works**
Three layers keep the homelab private: (1) the **tailnet policy**: members reach only the ingress proxies, on 443 and 80; servers reach each other only on the cluster's ports; (2) the **host firewall**: each server drops every packet that doesn't arrive on the tailnet or the cluster's own interfaces; (3) **nothing is published on the LAN**: no ServiceLB, no hostPort, no router forwarding.

**Example from our projects** — the firewall Ansible writes on every server (`ansible/roles/firewall/templates`, rendered):
```text
table inet homelab {
  chain input {
    type filter hook input priority filter - 10; policy drop;
    ct state established,related accept
    ct state invalid drop
    iifname { "lo", "tailscale0", "cni0", "flannel.1" } accept
    udp dport 41641 accept
    ...
  }
}
```
and one grant of the tailnet policy (`tailscale/policy.hujson`):
```json
{ "src": ["autogroup:member"], "dst": ["tag:k8s-ingress"], "ip": ["tcp:443", "tcp:80"] }
```
`41641/udp` is Tailscale's own port, so WireGuard can reach the server from anywhere.

**Common mistake** — testing the firewall from the server itself. `lo` is trusted, so everything answers; test from another device on the LAN.

### Do
1. 👀 On a server (a root shell over Tailscale SSH): `nft list table inet homelab` → `policy drop` and the trusted interfaces.
2. 👀 From a device on the home Wi-Fi without Tailscale: `nc -vz -w 3 <lan-ip> 6443` → times out.
3. 👀 In homelab-infra, read the `tests` of `tailscale/policy.hujson`: what may a server reach, and what not? The admin console refuses a policy whose tests fail.

### Check
1. Name the three things that keep a guest on your Wi-Fi out.
> [!success]- Answer
> The firewall drops what doesn't come over the tailnet or the cluster's interfaces; the cluster publishes nothing on the LAN; the router forwards nothing.
2. A new member joins your tailnet. What can they reach, and what do they still need?
> [!success]- Answer
> Only the ingress proxies, on 443 and 80: the web addresses, not the servers or the Kubernetes API. To use an app they still need a Keycloak account with TOTP and the app's role.

**Milestone:** you can trace a request from your browser to an app — name, address, port, encryption, and why it's allowed — and debug "it doesn't connect" layer by layer.
