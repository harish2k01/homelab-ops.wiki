# ☁️ Cloudflare Tunnel

Two `cloudflared-deployment` replicas in namespace `cloudflare` connect outbound to Cloudflare. The tunnel token comes from Secret **cloudflare-tunnel-token**; remote ingress rules are managed outside these Helm values.

Public requests do not all share the same origin. `harish2k01.in`, `www.harish2k01.in`, and `umami.harish2k01.xyz` target **https://10.10.10.252:443**. The apex `harish2k01.xyz` and wildcard `*.harish2k01.xyz` target **https://10.10.10.200:443**, a separate origin hop outside the observed Kubernetes LoadBalancer Services. The rules use hostname/SNI matching and verify origin TLS.

Internal `*.k8s.harish2k01.xyz` is intended for private access. Cloudflare edge authentication policy is separate from connector readiness and must be checked in Cloudflare when investigating access behavior.

```mermaid
flowchart LR
  Visitor[Public client] --> Edge[Cloudflare DNS and edge policy]
  Edge --> Tunnel[cloudflared connectors]
  Tunnel --> Direct[10.10.10.252 Traefik: Ghost and Umami]
  Tunnel --> Proxy[10.10.10.200 origin: apex and wildcard]
  LAN[Private client and split DNS] --> Direct
  Direct --> Routes[HTTPRoute and Service]
```

## When public access fails but the internal app works

```sh
kubectl -n cloudflare get deployment cloudflared-deployment
kubectl -n cloudflare get pods -o wide
kubectl -n cloudflare logs deployment/cloudflared-deployment --tail=100
curl -I --resolve harish2k01.in:443:10.10.10.252 https://harish2k01.in/
curl -I --resolve harish2k01.xyz:443:10.10.10.200 https://harish2k01.xyz/
```

Ready replicas and registered tunnel connections establish connector health, not origin reachability. If direct origin access fails, follow that exact `.200` or `.252` path. If it succeeds and Cloudflare fails, inspect edge DNS, matching tunnel rule, TLS error, and Access policy.

A 404 can come from the tunnel's unmatched-rule fallback or Traefik's unmatched hostname/path. Preserve the hostname with `--resolve`; testing an IP URL can create a misleading TLS or routing failure.

## When connectors cannot register

Check pod events for Secret lookup/image/network failures, then connection errors in logs. The chart exposes readiness/metrics on **2000**. Do not print the token or rotate it before establishing whether authentication actually failed. A tunnel restart cannot fix a missing Kubernetes backend or an unavailable `.200` proxy.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/cloudflared/values.yaml), [complete origin/DNS reference](Live-network-reference).
