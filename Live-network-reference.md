# 🌐 Live network reference

> **Changed since this snapshot (checked 1 December 2026):**
> - Nodes run Talos v1.14.7 and Kubernetes v1.37.3.
> - Argo CD has 66 Applications: the root `argocd-apps` plus 65 children, all Synced and Healthy. Merging to `main` deploys; see [GitOps workflows](GitOps-workflows).
> - `portfolio-dev` and its route and Service are gone. New internal routes include `adguard-sync`, `olympus`, `profilarr`, `railwatch`, `verdaccio` and `zot` under `*.k8s.harish2k01.xyz`; 45 HTTPRoutes in total.
> - LoadBalancer addresses are unchanged: AdGuard DNS on `.251`, Traefik and Syncthing sharing `.252`. Traefik runs 2 replicas.

Observed **19 October 2026, IST**, using read-only Kubernetes context `admin@olympus`. Kubernetes inventories were captured during the live audit; tunnel configuration and sampled public DNS/edge checks were refreshed at **17:15 IST**. These addresses and statuses are a diagnostic snapshot, not permanent guarantees. Hostnames and private addresses are included intentionally; credentials, Secret payloads, private keys, cookies, and account-specific authentication identifiers are excluded.

The operating policy is that `*.k8s.harish2k01.xyz` is internal and non-public. The user states that Cloudflare authentication is used for intended public access. The audit distinguishes that policy from the particular Kubernetes, DNS, and tunnel configuration that could be observed. Read [Networking and access](Networking-and-access) for the architecture.

## Nodes and address layers

| Node | Role | Internal address | Kubernetes | OS |
| --- | --- | --- | --- | --- |
| apollo | worker | `10.10.10.222` | v1.35.6 | Talos (v1.13.0) |
| athena | worker | `10.10.10.223` | v1.35.6 | Talos (v1.13.0) |
| hermes | worker | `10.10.10.221` | v1.35.6 | Talos (v1.13.0) |
| zeus | control-plane | `10.10.10.220` | v1.35.6 | Talos (v1.13.0) |

All four nodes were Ready, with no external node addresses. The Kubernetes Service is `10.96.0.1:443`; CoreDNS is `10.96.0.10:53` (TCP/UDP). These cluster IPs are distinct from the node/LAN addresses and from pod addresses. The control-plane node is `zeus` at `10.10.10.220`; that does not assert that every client kubeconfig uses that node address directly.

## LoadBalancer and Gateway endpoints

| Namespace / Service | Cluster IP | LAN address | Exposed ports | NodePorts |
| --- | --- | --- | --- | --- |
| `adguard-home/adguard-home` | `10.104.66.66` | `10.10.10.251` | 53/TCP, 53/UDP | 31210/TCP, 31210/UDP |
| `syncthing/syncthing` | `10.108.223.38` | `10.10.10.252` | 8384/TCP, 22000/TCP, 22000/UDP, 21027/UDP | 30871/TCP, 31321/TCP, 32109/UDP, 31620/UDP |
| `traefik/traefik` | `10.107.132.23` | `10.10.10.252` | 80/TCP, 443/TCP | 31926/TCP, 31972/TCP |

`ingress-pool` has `10.10.10.251–10.10.10.252`, with both IPv4 addresses assigned and zero available. `ingress-l2adv` supplies L2 advertisement. Traefik and Syncthing share `.252` intentionally through `metallb.io/allow-shared-ip: homelab-gateway`; they use distinct service ports. A new LoadBalancer allocation needs explicit capacity planning rather than assuming free space in this pool.

Gateway `traefik/traefik-gateway`, class `traefik`, advertises `10.10.10.252`. Its Accepted and Programmed conditions were True. Listener `web` uses HTTP/80 and had one attached route; `websecure` uses HTTPS/443 and had 35. Both accept routes from all namespaces. No Kubernetes Ingress objects existed in this snapshot.

## Hostnames, routes, and backend ports

All 35 HTTPRoutes had Accepted=True and ResolvedRefs=True. All referenced Kubernetes Service backends had at least one ready EndpointSlice endpoint. That validates reference resolution and current backend discovery, not the complete application transaction. The Traefik dashboard uses a `TraefikService` rather than a Kubernetes Service.

Every route below attaches to `traefik-gateway`. Unless noted, its parent listener is `websecure`, its path match is `/`, and its backend Service is in the route namespace.

| Namespace / HTTPRoute | Hostnames | Backend Services / ports | Special matching or listener |
| --- | --- | --- | --- |
| `adguard-home/adguard-home` | `adguard.k8s.harish2k01.xyz` | `adguard-home/adguard-home-web:80` |  |
| `argocd/argocd-server` | `argocd.k8s.harish2k01.xyz` | `argocd/argocd-server:80` |  |
| `bentopdf/bentopdf` | `bentopdf.k8s.harish2k01.xyz` | `bentopdf/bentopdf:80` |  |
| `firefly-iii/firefly-iii` | `firefly.k8s.harish2k01.xyz` | `firefly-iii/firefly-iii:80` |  |
| `firefly-iii/luma` | `luma.k8s.harish2k01.xyz` | `firefly-iii/luma:80` |  |
| `ghost/ghost` | `harish2k01.in` | `ghost/ghost-activitypub:8080`; `ghost/ghost:2368` | ActivityPub and well-known paths → 8080; remaining paths → 2368 |
| `headlamp/headlamp` | `headlamp.k8s.harish2k01.xyz` | `headlamp/headlamp:80` |  |
| `homepage/homepage` | `skynet.k8s.harish2k01.xyz` | `homepage/homepage:3000` |  |
| `immich/immich` | `immich.k8s.harish2k01.xyz` | `immich/immich-server:2283` |  |
| `longhorn-system/longhorn` | `longhorn.k8s.harish2k01.xyz` | `longhorn-system/longhorn-frontend:80` |  |
| `media/bazarr` | `bazarr.k8s.harish2k01.xyz` | `media/bazarr:6767` |  |
| `media/bazarr4k` | `bazarr-4k.k8s.harish2k01.xyz` | `media/bazarr4k:6767` |  |
| `media/prowlarr` | `prowlarr.k8s.harish2k01.xyz` | `media/prowlarr:9696` |  |
| `media/qbittorrent` | `qbittorrent.k8s.harish2k01.xyz` | `media/qbittorrent:8080` |  |
| `media/radarr` | `radarr.k8s.harish2k01.xyz` | `media/radarr:7878` |  |
| `media/radarr4k` | `radarr-4k.k8s.harish2k01.xyz` | `media/radarr4k:7878` |  |
| `media/seerr` | `jellyseerr.k8s.harish2k01.xyz` | `media/seerr:5055` |  |
| `media/sonarr` | `sonarr.k8s.harish2k01.xyz` | `media/sonarr:8989` |  |
| `media/sonarranime` | `sonarr-anime.k8s.harish2k01.xyz` | `media/sonarranime:8989` |  |
| `monitoring/alertmanager-operated` | `alertmanager.k8s.harish2k01.xyz` | `monitoring/alertmanager-operated:9093` |  |
| `monitoring/kube-prometheus-stack-grafana` | `grafana.k8s.harish2k01.xyz` | `monitoring/kube-prometheus-stack-grafana:80` |  |
| `monitoring/prometheus-operated` | `prometheus.k8s.harish2k01.xyz` | `monitoring/prometheus-operated:9090` |  |
| `monitoring/scrutiny` | `scrutiny.k8s.harish2k01.xyz` | `monitoring/scrutiny:8080` |  |
| `monitoring/speedtest-tracker` | `speedtest.k8s.harish2k01.xyz` | `monitoring/speedtest-tracker:80` |  |
| `monitoring/uptime-kuma` | `uptimekuma.k8s.harish2k01.xyz` | `monitoring/uptime-kuma:3001` |  |
| `papervault/papervault` | `papervault.k8s.harish2k01.xyz` | `papervault/papervault-api:8000`; `papervault/papervault-web:80` | `/api` → API, prefix rewritten to `/`; remaining paths → web; API request/backend timeouts 360s/330s |
| `portfolio/portfolio-dev` | `portfolio-dev.k8s.harish2k01.xyz` | `portfolio/portfolio-dev:80` |  |
| `portfolio/portfolio-next` | `harish2k01.xyz`, `portfolio.k8s.harish2k01.xyz` | `portfolio/portfolio-next:80` |  |
| `portfolio/portfolio-prod` | `v1.harish2k01.xyz`, `portfolio-v1.k8s.harish2k01.xyz` | `portfolio/portfolio-prod:80` |  |
| `railwatch/railwatch` | `railwatch.k8s.harish2k01.xyz` | `railwatch/railwatch:80` |  |
| `sonarqube/sonarqube-sonarqube-http-route` | `sonarqube.k8s.harish2k01.xyz` | `sonarqube/sonarqube-sonarqube:9000` | No sectionName: attaches to HTTP and HTTPS |
| `syncthing/syncthing` | `syncthing.k8s.harish2k01.xyz` | `syncthing/syncthing:8384` |  |
| `traefik/traefik-dashboard` | `traefik.k8s.harish2k01.xyz` | `traefik/api@internal (TraefikService)` |  |
| `umami/umami` | `umami.harish2k01.xyz` | `umami/umami:3000` |  |
| `vaultwarden/vaultwarden` | `vaultwarden.k8s.harish2k01.xyz` | `vaultwarden/vaultwarden:80` |  |

Ghost routes `/.ghost/activitypub/`, `/.well-known/webfinger`, and `/.well-known/nodeinfo` to `ghost-activitypub:8080`; the ordinary site uses `ghost:2368`. The existence of `www.harish2k01.in` in tunnel configuration does not create a separate matching HTTPRoute here; canonical-host handling must be understood across the edge and origin.

SonarQube has no listener sectionName and was reachable with HTTP/80 from the internal workstation (200). Argo CD, which selects the HTTPS listener explicitly, returned 404 over HTTP. This is observed behavior, not a claim that all sites force HTTPS.

## TLS certificate

`traefik/wildcard-k8s` uses ClusterIssuer `letsencrypt-cloudflare` and produces Secret `wildcard-k8s-tls`, referenced by the HTTPS listener. Certificate Ready=True. SANs are `*.k8s.harish2k01.xyz`, `harish2k01.in`, `umami.harish2k01.xyz`, `harish2k01.xyz`, and `v1.harish2k01.xyz`.

- Valid from: `2026-09-28T15:22:39Z`.
- Expires: `2026-12-27T15:22:38Z`.
- Scheduled renewal: `2026-11-27T15:22:38Z`.

Certificate status and SANs were read from the Certificate resource; no TLS private-key or Secret data was retrieved. A wildcard certificate establishes hostname coverage, not public exposure or authentication policy.

## Cloudflare Tunnel and split DNS

The tunnel has two Ready connector pods in namespace `cloudflare`, on nodes `hermes` and `athena`. Their image is `cloudflare/cloudflared:2026.3.0`. The deployment references `TUNNEL_TOKEN` through Secret-backed environment configuration. The registration credential was not read. Remote ingress rules were observed in connector logs and only hostname/origin/TLS-validation facts were retained here:

| Remote tunnel hostname rule | Origin |
| --- | --- |
| `harish2k01.in` | `https://10.10.10.252:443` |
| `www.harish2k01.in` | `https://10.10.10.252:443` |
| `umami.harish2k01.xyz` | `https://10.10.10.252:443` |
| `harish2k01.xyz` | `https://10.10.10.200:443` |
| `*.harish2k01.xyz` | `https://10.10.10.200:443` |
| Unmatched request | `http_status:404` |

Every observed hostname entry had origin TLS verification enabled and `matchSNItoHost: true`. The wildcard entry had `originRequest.access.required: false` with no audience tags. This means connector-side Access JWT validation is not required by that entry. **It does not prove that Cloudflare edge Access policies are absent.** The user-stated edge authentication policy remains distinct from the external Access configuration, which this Kubernetes audit did not inspect.

`.200` is not one of the observed Kubernetes LoadBalancer addresses. It is a separate origin hop; do not assume its host-based reverse-proxy and authentication behavior from the cluster route table. A public hostname and an internal alias can map to the same Kubernetes Service without taking the same full network path.

| Name | Workstation DNS result | Sampled public DNS result |
| --- | --- | --- |
| `harish2k01.xyz`, `v1.harish2k01.xyz` | `10.10.10.200` | Cloudflare edge IPv4s `104.21.47.56`, `172.67.144.218` |
| `harish2k01.in` | `10.10.10.252` | Cloudflare edge IPv4s `104.21.87.250`, `172.67.148.239` |
| `umami.harish2k01.xyz` | `10.10.10.252` | Cloudflare edge IPv4s `104.21.47.56`, `172.67.144.218` |
| `argocd.k8s.harish2k01.xyz`, `grafana.k8s.harish2k01.xyz` | `10.10.10.252` | Cloudflare edge IPv4s `104.21.47.56`, `172.67.144.218` |

Public DNS was queried using Cloudflare's DNS-over-HTTPS endpoint to avoid the workstation's split DNS. Edge HTTPS probes preserved the hostname/SNI while overriding the connection to a returned edge IP. The apex, v1, Ghost, and Umami returned 200 through Cloudflare in the earlier audit checks; the apex was reconfirmed at 17:15 IST. Sampled internal Argo CD/Grafana names failed TLS negotiation at the edge in both rounds (Windows curl exit 35). These tests show the tested paths' behavior; they are not a complete publication, firewall, or Access-policy audit. Public wildcard DNS resolution alone does not establish that an internal application is exposed.

## Complete Service lookup

Use this lookup to distinguish application backends, databases, operator webhooks, metrics ports, and headless discovery. `None` denotes a headless Service, not a missing object. A ClusterIP is a cluster virtual address, not a LAN exposure declaration. Ports listed are Service ports rather than assumed container ports.

| Namespace / Service | Type | Cluster IP | Ports |
| --- | --- | --- | --- |
| `adguard-home/adguard-home` | LoadBalancer | `10.104.66.66` | 53/TCP, 53/UDP |
| `adguard-home/adguard-home-web` | ClusterIP | `10.111.10.32` | 80/TCP |
| `argocd/argocd-application-controller-metrics` | ClusterIP | `10.98.34.212` | 8082/TCP |
| `argocd/argocd-applicationset-controller` | ClusterIP | `10.108.242.156` | 7000/TCP |
| `argocd/argocd-applicationset-controller-metrics` | ClusterIP | `10.111.68.67` | 8080/TCP |
| `argocd/argocd-notifications-controller-metrics` | ClusterIP | `10.111.210.32` | 9001/TCP |
| `argocd/argocd-redis` | ClusterIP | `10.107.216.242` | 6379/TCP |
| `argocd/argocd-repo-server` | ClusterIP | `10.106.19.94` | 8081/TCP |
| `argocd/argocd-repo-server-metrics` | ClusterIP | `10.111.14.86` | 8084/TCP |
| `argocd/argocd-server` | ClusterIP | `10.100.8.45` | 80/TCP, 443/TCP |
| `argocd/argocd-server-metrics` | ClusterIP | `10.104.73.170` | 8083/TCP |
| `bentopdf/bentopdf` | ClusterIP | `10.103.52.134` | 80/TCP |
| `cert-manager/cert-manager` | ClusterIP | `10.96.224.82` | 9402/TCP |
| `cert-manager/cert-manager-cainjector` | ClusterIP | `10.96.179.10` | 9402/TCP |
| `cert-manager/cert-manager-webhook` | ClusterIP | `10.97.98.40` | 443/TCP, 9402/TCP |
| `cloudnative-pg/cnpg-webhook-service` | ClusterIP | `10.100.217.61` | 443/TCP |
| `default/kubernetes` | ClusterIP | `10.96.0.1` | 443/TCP |
| `firefly-iii/firefly-iii` | ClusterIP | `10.102.62.185` | 80/TCP |
| `firefly-iii/firefly-iii-postgres` | ClusterIP | `None` | 5432/TCP |
| `firefly-iii/luma` | ClusterIP | `10.103.225.169` | 80/TCP |
| `ghost/ghost` | ClusterIP | `10.106.221.86` | 2368/TCP |
| `ghost/ghost-activitypub` | ClusterIP | `10.111.53.147` | 8080/TCP |
| `ghost/ghost-mysql` | ClusterIP | `None` | 3306/TCP |
| `headlamp/headlamp` | ClusterIP | `10.107.64.205` | 80/TCP |
| `homepage/homepage` | ClusterIP | `10.105.151.29` | 3000/TCP |
| `immich/immich-database-r` | ClusterIP | `10.97.41.120` | 5432/TCP |
| `immich/immich-database-ro` | ClusterIP | `10.101.19.126` | 5432/TCP |
| `immich/immich-database-rw` | ClusterIP | `10.110.80.72` | 5432/TCP |
| `immich/immich-machine-learning` | ClusterIP | `10.104.212.123` | 3003/TCP |
| `immich/immich-server` | ClusterIP | `10.110.252.162` | 2283/TCP, 8081/TCP, 8082/TCP |
| `immich/immich-valkey` | ClusterIP | `10.104.165.65` | 6379/TCP |
| `kube-system/kube-dns` | ClusterIP | `10.96.0.10` | 53/UDP, 53/TCP, 9153/TCP |
| `kube-system/kube-prometheus-stack-coredns` | ClusterIP | `None` | 9153/TCP |
| `kube-system/kube-prometheus-stack-kube-controller-manager` | ClusterIP | `None` | 10257/TCP |
| `kube-system/kube-prometheus-stack-kube-etcd` | ClusterIP | `None` | 2381/TCP |
| `kube-system/kube-prometheus-stack-kube-scheduler` | ClusterIP | `None` | 10259/TCP |
| `kube-system/kube-prometheus-stack-kubelet` | ClusterIP | `None` | 10250/TCP, 4194/TCP, 10255/TCP |
| `kube-system/metrics-server` | ClusterIP | `10.101.241.111` | 443/TCP |
| `kube-system/sealed-secrets-controller` | ClusterIP | `10.97.20.19` | 8080/TCP |
| `kube-system/sealed-secrets-controller-metrics` | ClusterIP | `10.100.228.220` | 8081/TCP |
| `longhorn-system/longhorn-admission-webhook` | ClusterIP | `10.97.50.254` | 9502/TCP |
| `longhorn-system/longhorn-backend` | ClusterIP | `10.97.24.255` | 9500/TCP |
| `longhorn-system/longhorn-frontend` | ClusterIP | `10.102.109.158` | 80/TCP |
| `longhorn-system/longhorn-recovery-backend` | ClusterIP | `10.106.0.252` | 9503/TCP |
| `media/bazarr` | ClusterIP | `10.97.198.7` | 6767/TCP |
| `media/bazarr4k` | ClusterIP | `10.109.140.211` | 6767/TCP |
| `media/flaresolverr` | ClusterIP | `10.105.188.66` | 8191/TCP |
| `media/prowlarr` | ClusterIP | `10.111.215.195` | 9696/TCP |
| `media/qbittorrent` | ClusterIP | `10.101.131.157` | 8080/TCP |
| `media/radarr` | ClusterIP | `10.96.64.40` | 7878/TCP |
| `media/radarr4k` | ClusterIP | `10.108.213.152` | 7878/TCP |
| `media/seerr` | ClusterIP | `10.96.245.5` | 5055/TCP |
| `media/sonarr` | ClusterIP | `10.98.66.158` | 8989/TCP |
| `media/sonarranime` | ClusterIP | `10.104.54.11` | 8989/TCP |
| `media/tor-proxy` | ClusterIP | `10.111.89.96` | 9150/TCP |
| `metallb-system/frr-k8s-webhook-service` | ClusterIP | `10.105.40.199` | 443/TCP |
| `metallb-system/metallb-webhook-service` | ClusterIP | `10.97.154.1` | 443/TCP |
| `monitoring/alertmanager-operated` | ClusterIP | `None` | 9093/TCP, 9094/TCP, 9094/UDP |
| `monitoring/alloy` | ClusterIP | `10.101.226.228` | 12345/TCP |
| `monitoring/kube-prometheus-stack-alertmanager` | ClusterIP | `10.110.212.151` | 9093/TCP, 8080/TCP |
| `monitoring/kube-prometheus-stack-grafana` | ClusterIP | `10.110.229.167` | 80/TCP |
| `monitoring/kube-prometheus-stack-kube-state-metrics` | ClusterIP | `10.100.194.253` | 8080/TCP |
| `monitoring/kube-prometheus-stack-operator` | ClusterIP | `10.97.56.207` | 443/TCP |
| `monitoring/kube-prometheus-stack-prometheus` | ClusterIP | `10.104.210.66` | 9090/TCP, 8080/TCP |
| `monitoring/kube-prometheus-stack-prometheus-node-exporter` | ClusterIP | `10.109.101.188` | 9100/TCP |
| `monitoring/loki` | ClusterIP | `10.103.173.104` | 3100/TCP, 9095/TCP, 9096/TCP |
| `monitoring/loki-headless` | ClusterIP | `None` | 3100/TCP, 9095/TCP, 9096/TCP |
| `monitoring/loki-memberlist` | ClusterIP | `None` | 7946/TCP |
| `monitoring/prometheus-operated` | ClusterIP | `None` | 9090/TCP |
| `monitoring/pve-exporter` | ClusterIP | `10.109.229.2` | 9221/TCP |
| `monitoring/qbittorrent-exporter` | ClusterIP | `10.109.103.22` | 8090/TCP |
| `monitoring/robusta-forwarder` | ClusterIP | `10.110.27.62` | 80/TCP |
| `monitoring/robusta-runner` | ClusterIP | `10.98.120.28` | 80/TCP |
| `monitoring/scrutiny` | ClusterIP | `10.108.64.25` | 8080/TCP |
| `monitoring/smartctl-exporter` | ClusterIP | `10.100.190.173` | 9633/TCP, 9634/TCP |
| `monitoring/speedtest-tracker` | ClusterIP | `10.101.137.55` | 80/TCP |
| `monitoring/uptime-kuma` | ClusterIP | `10.101.53.169` | 3001/TCP |
| `monitoring/uptime-kuma-db` | ClusterIP | `None` | 3306/TCP |
| `papervault/papervault-api` | ClusterIP | `10.110.193.108` | 8000/TCP |
| `papervault/papervault-database-r` | ClusterIP | `10.108.225.110` | 5432/TCP |
| `papervault/papervault-database-ro` | ClusterIP | `10.97.235.216` | 5432/TCP |
| `papervault/papervault-database-rw` | ClusterIP | `10.100.163.227` | 5432/TCP |
| `papervault/papervault-embeddings` | ClusterIP | `10.109.236.167` | 80/TCP |
| `papervault/papervault-model` | ClusterIP | `10.107.11.69` | 11434/TCP |
| `papervault/papervault-object-storage` | ClusterIP | `10.103.201.87` | 9000/TCP |
| `papervault/papervault-parser` | ClusterIP | `10.103.242.104` | 5001/TCP |
| `papervault/papervault-redis` | ClusterIP | `10.102.7.118` | 6379/TCP |
| `papervault/papervault-reranker` | ClusterIP | `10.97.134.149` | 80/TCP |
| `papervault/papervault-web` | ClusterIP | `10.104.27.20` | 80/TCP |
| `portfolio/portfolio-dev` | ClusterIP | `10.99.156.186` | 80/TCP |
| `portfolio/portfolio-next` | ClusterIP | `10.102.14.40` | 80/TCP |
| `portfolio/portfolio-prod` | ClusterIP | `10.97.209.180` | 80/TCP |
| `railwatch/railwatch` | ClusterIP | `10.110.186.194` | 80/TCP |
| `railwatch/railwatch-backend` | ClusterIP | `10.109.195.236` | 3001/TCP |
| `railwatch/railwatch-postgres` | ClusterIP | `None` | 5432/TCP |
| `sonarqube/sonarqube-database-r` | ClusterIP | `10.100.246.13` | 5432/TCP |
| `sonarqube/sonarqube-database-ro` | ClusterIP | `10.104.206.207` | 5432/TCP |
| `sonarqube/sonarqube-database-rw` | ClusterIP | `10.97.183.100` | 5432/TCP |
| `sonarqube/sonarqube-sonarqube` | ClusterIP | `10.109.232.145` | 9000/TCP |
| `syncthing/syncthing` | LoadBalancer | `10.108.223.38` | 8384/TCP, 22000/TCP, 22000/UDP, 21027/UDP |
| `tailscale/tailscale` | ClusterIP | `10.96.88.187` | 9002/TCP |
| `traefik/traefik` | LoadBalancer | `10.107.132.23` | 80/TCP, 443/TCP |
| `umami/umami` | ClusterIP | `10.107.55.44` | 3000/TCP |
| `umami/umami-db` | ClusterIP | `None` | 5432/TCP |
| `vaultwarden/vaultwarden` | ClusterIP | `10.97.173.84` | 80/TCP |

## Rechecking a broken path

```sh
kubectl config current-context
kubectl -n traefik get gateway traefik-gateway
kubectl get httproute -A
kubectl -n <namespace> describe httproute <route>
kubectl -n <namespace> get service <service>
kubectl -n <namespace> get endpointslice -l kubernetes.io/service-name=<service>
kubectl -n traefik get certificate wildcard-k8s
kubectl -n metallb-system get ipaddresspool,l2advertisement
curl --resolve grafana.k8s.harish2k01.xyz:443:10.10.10.252 https://grafana.k8s.harish2k01.xyz/
```

Keep DNS, network reachability, TLS SNI/certificate validation, HTTP host/path matching, authentication, and backend readiness as distinct checks. For public failures, first identify whether the matching tunnel rule targets `.200` or `.252`. Do not bypass authentication, disable TLS checks, or publish credentials merely to make an endpoint probe succeed.

Live evidence: read-only `kubectl get nodes`, `services`, `gateways`, `httproutes`, `ingresses`, `endpointslices`, `ipaddresspools`, `l2advertisements`, and `certificates`; targeted connector Deployment metadata and sanitized log-derived ingress rules; local DNS, public DNS-over-HTTPS, and hostname-preserving HTTP probes. Configuration references: [Traefik](https://github.com/harish2k01/homelab-ops/blob/main/charts/traefik/values.yaml), [Gateway resources](https://github.com/harish2k01/homelab-ops/tree/main/charts/traefik), [MetalLB](https://github.com/harish2k01/homelab-ops/tree/main/charts/metallb), [cert-manager](https://github.com/harish2k01/homelab-ops/tree/main/charts/cert-manager), [Cloudflared](https://github.com/harish2k01/homelab-ops/blob/main/charts/cloudflared/values.yaml), [Syncthing](https://github.com/harish2k01/homelab-ops/blob/main/charts/syncthing/values.yaml).
