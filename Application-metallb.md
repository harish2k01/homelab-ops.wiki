# 🌐 MetalLB LAN addresses

MetalLB assigns LAN addresses to LoadBalancer Services; it does not provide HTTP routing, DNS, or certificates. Controller and speaker components run in **metallb-system**. Pool **ingress-pool** contains only **10.10.10.251–10.10.10.252**, advertised by **ingress-l2adv**.

**.251** belongs to AdGuard DNS. **.252** is intentionally shared by Traefik (80/443) and Syncthing (8384/22000/21027) with annotation **metallb.io/allow-shared-ip: homelab-gateway**. Both pool addresses are allocated. **10.10.10.200 is not a Kubernetes LoadBalancer here**; it is a separate tunnel origin.

## When a Service remains Pending

```sh
kubectl -n metallb-system get ipaddresspool ingress-pool -o yaml
kubectl -n metallb-system get l2advertisement ingress-l2adv
kubectl get service -A
kubectl -n metallb-system logs deployment/metallb-controller --tail=100
```

Inspect the Service events for allocation/sharing conflicts. A new LoadBalancer cannot assume an unused address in this exhausted pool. Sharing requires compatible annotations and nonconflicting ports; do not assign `.252` to an arbitrary service to bypass allocation.

## When the address exists but LAN clients cannot reach it

```sh
kubectl -n metallb-system get daemonset metallb-speaker
kubectl -n metallb-system get pods -o wide
kubectl -n traefik get service traefik
kubectl -n adguard-home get service adguard-home
```

Check speakers, L2 advertisement eligibility, client VLAN/subnet path, and backend readiness. An assigned EXTERNAL-IP proves allocation only. If Traefik answers at `.252` but returns 404 for one host, the address works; follow the HTTPRoute instead. If only AdGuard fails, account for its `externalTrafficPolicy: Local` and endpoint node.

Before expanding the pool, reserve addresses outside DHCP and verify LAN ownership. Keep the address/source changes in Git to avoid duplicate IPs or self-heal reverting a temporary edit.

Sources: [pool/advertisement manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/metallb), [network map](Live-network-reference).
