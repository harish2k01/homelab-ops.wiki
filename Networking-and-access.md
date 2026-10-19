# Networking and access

## Gateway routing

Traefik uses the Kubernetes Gateway provider. Its Kubernetes Ingress provider is explicitly disabled in the checked-in values. The separate ingress-nginx Application remains in use with the `nginx` IngressClass; it should not be confused with the Gateway API route path.

The `traefik` GatewayClass has controller name `traefik.io/gateway-controller`. The `traefik-gateway` Gateway lives in `traefik` and provides two listeners:

| Listener | Port | Protocol | Purpose |
| --- | --- | --- | --- |
| `web` | 80 | HTTP | HTTP routing |
| `websecure` | 443 | HTTPS | TLS termination and HTTPS routing |

Both listeners allow routes from all namespaces. Individual HTTPRoutes attach through `parentRefs`; most application routes choose `sectionName: websecure` and reference the Gateway in namespace `traefik`. Their backend references select a Kubernetes Service and port. A healthy Deployment alone cannot prove the complete route works: Gateway acceptance, route attachment, Service selectors, and ready endpoints all matter.

The HTTPS listener references `wildcard-k8s-tls` in its own namespace. HTTP listener existence does not imply an HTTP-to-HTTPS redirect; the checked-in `web` redirection entry is empty. Configure redirection deliberately if needed for a particular route or listener.

## Certificates and external addressing

cert-manager uses ClusterIssuer `letsencrypt-cloudflare`, the production Let's Encrypt ACME endpoint, and Cloudflare DNS-01 validation. The `wildcard-k8s` Certificate in `traefik` produces Secret `wildcard-k8s-tls`. The DNS API token is referenced through `cloudflare-api-token-secret`; its value is not documented here.

MetalLB provides the address pool and L2 advertisement resources needed by bare-metal LoadBalancer Services. An allocated Service address still depends on functioning network advertisement and client routing. The wiki omits the private address pool: reproduce this design using addresses reserved for your own network.

The useful diagnostic chain is **client DNS → reachable LoadBalancer endpoint → Gateway listener and certificate → accepted HTTPRoute → Service port → ready pod endpoint**. DNS records and router/firewall settings outside the manifests are not reconstructed by applying this repository.

## Cloudflared and Tailscale

Cloudflared runs two connector replicas using an existing tunnel-token Secret. Its readiness endpoint and metrics use port 2000. Topology spread requires the connectors to occupy different `topology.kubernetes.io/zone` domains with `DoNotSchedule`; the second replica can remain Pending when the cluster lacks two eligible zones. Hostname-to-origin tunnel configuration is external state, so the connector chart alone does not enumerate every published route.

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

Sources: [Traefik values](https://github.com/harish2k01/homelab-ops/blob/main/charts/traefik/values.yaml), [Gateway resources](https://github.com/harish2k01/homelab-ops/tree/main/manifests/traefik), [cert-manager resources](https://github.com/harish2k01/homelab-ops/tree/main/manifests/cert-manager), [MetalLB resources](https://github.com/harish2k01/homelab-ops/tree/main/manifests/metallb), [Cloudflared values](https://github.com/harish2k01/homelab-ops/blob/main/charts/cloudflared/values.yaml), [Tailscale values](https://github.com/harish2k01/homelab-ops/blob/main/charts/tailscale/values.yaml).
