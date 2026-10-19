# 🌐 Networking and access

The operating policy is that `*.k8s.harish2k01.xyz` is an internal, non-public zone. Public hostnames have a separate Cloudflare Tunnel entry path. See the [live network reference](Live-network-reference) for the 19 October 2026 audit, exact addresses, all route/backend mappings, and observations that qualify the repository-derived description below.

## Gateway routing

Traefik uses the Kubernetes Gateway provider. Its Kubernetes Ingress provider is explicitly disabled in the checked-in values. The repository also includes ingress-nginx configuration, but the live audit found no Kubernetes Ingress objects or ingress-nginx Service; it should not be described as an observed active request path.

The `traefik` GatewayClass has controller name `traefik.io/gateway-controller`. The `traefik-gateway` Gateway lives in `traefik` and provides two listeners:

| Listener | Port | Protocol | Purpose |
| --- | --- | --- | --- |
| `web` | 80 | HTTP | HTTP routing |
| `websecure` | 443 | HTTPS | TLS termination and HTTPS routing |

Both listeners allow routes from all namespaces. Individual HTTPRoutes attach through `parentRefs`; most application routes choose `sectionName: websecure` and reference the Gateway in namespace `traefik`. Their backend references select a Kubernetes Service and port. A healthy Deployment alone cannot prove the complete route works: Gateway acceptance, route attachment, Service selectors, and ready endpoints all matter.

The HTTPS listener references `wildcard-k8s-tls` in its own namespace. HTTP listener existence does not imply an HTTP-to-HTTPS redirect; the checked-in `web` redirection entry is empty. Configure redirection deliberately if needed for a particular route or listener.

## Certificates and external addressing

cert-manager uses ClusterIssuer `letsencrypt-cloudflare`, the production Let's Encrypt ACME endpoint, and Cloudflare DNS-01 validation. The `wildcard-k8s` Certificate in `traefik` produces Secret `wildcard-k8s-tls`. The DNS API token is referenced through `cloudflare-api-token-secret`; its value is not documented here.

MetalLB provides the address pool and L2 advertisement resources needed by bare-metal LoadBalancer Services. Live `ingress-pool` spans `10.10.10.251–10.10.10.252`, with both addresses allocated. AdGuard Home exposes DNS at `.251`; Traefik and Syncthing share `.252` on distinct ports using sharing key `homelab-gateway`. An allocated Service address still depends on functioning network advertisement and client routing. Reproduce the design using addresses reserved for your own network.

The useful diagnostic chain is **client DNS → reachable LoadBalancer endpoint → Gateway listener and certificate → accepted HTTPRoute → Service port → ready pod endpoint**. DNS records and router/firewall settings outside the manifests are not reconstructed by applying this repository.

## Cloudflared and Tailscale

Cloudflared runs two connector replicas using an existing tunnel-token Secret. Its readiness endpoint and metrics use port 2000. Topology spread balances matching pods across eligible `topology.kubernetes.io/zone` domains with `maxSkew: 1` and `DoNotSchedule`. With no `minDomains`, it does not guarantee two-zone placement when only one eligible zone exists. Diagnose a Pending connector from its scheduling event, node labels, and eligible capacity. Hostname-to-origin tunnel configuration is external state, so the connector chart alone does not enumerate every published route.

Tailscale has its own chart values and authentication Secret manifest. Its private access path is separate from LAN MetalLB exposure and Cloudflare tunnels. Tailnet administration, approved devices, routes, and access policy are not all represented by this repository. AdGuard Home supplies the lab's DNS service; application URLs depend on the surrounding DNS configuration as well as cluster routes.

## Read-only checks

```sh
kubectl get gatewayclass
kubectl -n traefik get gateway traefik-gateway
kubectl get httproute -A
kubectl -n traefik describe gateway traefik-gateway
kubectl -n traefik get certificate wildcard-k8s
kubectl get clusterissuer letsencrypt-cloudflare
kubectl -n metallb-system get ipaddresspool,l2advertisement
kubectl -n <application-namespace> get service,endpointslice,pods
```

For a broken route, describe that HTTPRoute and look at `Accepted` and `ResolvedRefs` before changing the application. For certificate problems, inspect Certificate and challenge status without printing Secret contents. Port-forwarding an application Service can isolate the backend from DNS, Gateway, and TLS problems.

## Live paths and access policy

The internal path is local DNS → `10.10.10.252:443` → Traefik Gateway → HTTPRoute → Service/port → ready pod. The public path is Cloudflare edge → Tunnel → the origin selected by remote tunnel configuration. Tunnel rules observed in connector logs send Ghost and Umami to `https://10.10.10.252:443`, while the portfolio apex and `*.harish2k01.xyz` use `https://10.10.10.200:443`. The latter is a separate origin outside the Kubernetes LoadBalancer addresses; its reverse-proxy rules are not reconstructed from Kubernetes HTTPRoutes.

The user states that Cloudflare authentication protects the intended public access paths. Edge Access applications/policies were not inspected through the Cloudflare administrative API. The tunnel's wildcard origin configuration has `access.required: false`, meaning connector-side Access JWT validation is not required there; this does **not** establish that edge Access policies are absent. The tunnel registration token authenticates the connector to Cloudflare, separately from end-user authentication. Application logins and internal-zone routing remain additional boundaries.

Sampled public DNS lookups for Argo CD/Grafana internal hostnames returned Cloudflare edge addresses, while workstation DNS resolved them to `.252`. Direct edge HTTPS probes for those internal names failed during TLS negotiation, while the apex returned 200. This records wildcard DNS behavior and the tested path's result; it does not establish that internal services are publicly reachable or prove all access controls. The internal zone remains non-public by operating policy.

At the audit, the single Gateway was Accepted and Programmed, all 35 HTTPRoutes were Accepted with ResolvedRefs, and all referenced Service backends had ready EndpointSlice endpoints. SonarQube's route omits `sectionName`, so it attaches to HTTP as well as HTTPS; an internal HTTP request returned 200. Most other routes select `websecure` explicitly. Gateway and endpoint status are not substitutes for end-to-end application checks.

Sources: live context `admin@olympus`, audited 19 October 2026; [live network reference](Live-network-reference), [Traefik values](https://github.com/harish2k01/homelab-ops/blob/main/charts/traefik/values.yaml), [Gateway resources](https://github.com/harish2k01/homelab-ops/tree/main/manifests/traefik), [cert-manager resources](https://github.com/harish2k01/homelab-ops/tree/main/manifests/cert-manager), [MetalLB resources](https://github.com/harish2k01/homelab-ops/tree/main/manifests/metallb), [Cloudflared values](https://github.com/harish2k01/homelab-ops/blob/main/charts/cloudflared/values.yaml), [Tailscale values](https://github.com/harish2k01/homelab-ops/blob/main/charts/tailscale/values.yaml).
