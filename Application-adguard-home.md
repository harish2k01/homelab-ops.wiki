# 🛡️ AdGuard Home

AdGuard is the LAN DNS filtering service. Clients query **10.10.10.251:53** over UDP or TCP through MetalLB Service `adguard-home/adguard-home`. The web interface takes a different path: `adguard.k8s.harish2k01.xyz` → Traefik at **10.10.10.252:443** → HTTPRoute `adguard-home` → Service `adguard-home-web:80`.

The single Deployment stores both configuration and runtime data on a 512 MiB Longhorn claim, mounted under `/opt/adguardhome/conf` and `/opt/adguardhome/work`. DNS rewrites and filter settings edited in the UI belong to that persisted application state; the Helm values alone do not recreate them.

## When LAN DNS stops working

```sh
nslookup argocd.k8s.harish2k01.xyz 10.10.10.251
nslookup example.com 10.10.10.251
kubectl -n adguard-home get deployment adguard-home
kubectl -n adguard-home get svc adguard-home adguard-home-web
kubectl -n adguard-home get endpointslice,pvc
kubectl -n adguard-home logs deployment/adguard-home --tail=100
```

The DNS Service should retain `.251`, and its EndpointSlices should have a ready pod. Both lookup failures suggest the DNS listener, endpoint, or LAN path. Public lookup success with a wrong internal address points to AdGuard rewrites/upstream DNS rather than the Traefik route. Test TCP DNS too if only some queries time out.

The Service uses `externalTrafficPolicy: Local`: verify MetalLB advertisement and the node hosting the ready pod before blaming upstream resolution. See [MetalLB](Application-metallb).

## When DNS works but the UI fails

```sh
kubectl -n adguard-home describe httproute adguard-home
curl -I --resolve adguard.k8s.harish2k01.xyz:443:10.10.10.252 https://adguard.k8s.harish2k01.xyz/
```

Accepted/ResolvedRefs and a ready web endpoint separate routing from application failure. A mount error or missing UI configuration calls for [Longhorn diagnosis](Application-longhorn). Preserve the configuration volume before rebuilding the pod or reinstalling; reinstalling DNS without its rewrites can leave every internal service apparently broken.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/adguard-home/values.yaml), [supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/adguard-home).
