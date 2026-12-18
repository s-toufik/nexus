---
type: concept
domain: Networking
level: intermediate
tags: [concept, networking, security]
updated: 2026-12-18
---

# TLS and certificates

> TLS encrypts a connection and proves the server is who it claims to be. The proof is a **certificate**: the server's public key and name, signed by a **certificate authority** your device trusts.

## Why it matters
Without TLS anyone on the path reads passwords and cookies. Without a *valid* certificate, browsers warn, `Secure` cookies don't work, and programs refuse to connect. HTTPS is the baseline for anything with a sign-in.

## How it works
- **Handshake** (TLS 1.3): client says hello with the name it wants (**SNI**); server sends its certificate chain; client checks the signature chain up to a trusted root, the name, the dates; both derive session keys; the rest is encrypted.
- **Certificate**: subject names (SAN: `<name>.<tailnet>`), public key, validity (often 90 days), issuer's signature.
- **CAs** like Let's Encrypt issue certificates after an **ACME challenge** proving you control the name (HTTP or DNS).
- **Termination**: the [[Reverse proxy]] holds the certificate and decrypts; traffic behind it may be plain HTTP inside a trusted network.
- **mTLS**: both sides present certificates.

## In our projects
- Tailscale issues a Let's Encrypt certificate for each Tailscale Service, `<name>.<tailnet>`, once the policy approves it (MagicDNS and HTTPS on in the admin console). The `ingress` proxy group holds it and terminates TLS ([[Homelab gateway and sign-in]]).
- The Kubernetes API is served the same way, by the `api` proxy group at `homelab-api.<tailnet>`.
- Inside the cluster most traffic is plain HTTP between pods; PostgreSQL connections use TLS (`sslmode=require`) with CloudNativePG's own CA.
- Between the servers, everything rides WireGuard on `tailscale0`, so even plain protocols are encrypted on the wire ([[Homelab cluster and network]]).

## Pitfalls we met
- A Service that never gets its certificate: in HTTPS-only mode the proxy waits for the certificate before advertising, and the certificate waits for the advertised Service to be approved. The HTTP-redirect annotation breaks the loop ([[Tailscale Kubernetes operator]]).
- `__Host-` and `Secure` cookies require HTTPS ([[Cookies and sessions]]).

## Check yourself
1. What exactly does a browser check before trusting a certificate?
> [!success]- Answer
> That the certificate chain is signed, link by link, up to a root CA it trusts; that the name it asked for (SNI) is in the certificate's SAN; that today is within its validity dates; and, during the handshake, that the server holds the private key matching the certificate.
2. Where is TLS terminated for `https://grafana.<tailnet>`, and is Grafana's traffic encrypted after that?
> [!success]- Answer
> At the `ingress` proxy group: it holds the certificate and decrypts. From the proxy to Grafana the traffic is plain HTTP between pods. Both run on the control plane, and when traffic does cross nodes, it rides WireGuard.

## Go further
- [Cloudflare: what is TLS?](https://www.cloudflare.com/learning/ssl/what-is-tls/)
- [The illustrated TLS 1.3 connection](https://tls13.xargs.org/) — every byte explained.
- [Let's Encrypt: how it works](https://letsencrypt.org/how-it-works/).
