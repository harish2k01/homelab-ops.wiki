# Application catalog

Every file in `argocd-apps/` on `main`, with its sources and live Argo CD state, checked **1 December 2026**. The root Application `argocd-apps` ([bootstrap/argocd-apps.yaml](https://github.com/harish2k01/homelab-ops/blob/main/bootstrap/argocd-apps.yaml)) syncs all of them, so this list is also what runs. Paths without a repository name are in `homelab-ops`.

| Application | Namespace | Chart/source revision | Live Argo CD state |
|---|---|---|---|
| [adguard-home](Application-adguard-home) | `adguard-home` | adguard-home @ 0.2.2; charts/adguard-home @ main | Synced / Healthy |
| [adguardhome-sync](Application-adguardhome-sync) | `adguard-home` | adguardhome-sync @ 0.2.0; charts/adguardhome-sync @ main | Synced / Healthy |
| [alloy](Application-alloy) | `monitoring` | alloy @ 1.11.0 | Synced / Healthy |
| [argocd](Application-argocd) | `argocd` | argo-cd @ 10.2.2; charts/argocd @ main | Synced / Healthy |
| [bazarr](Application-bazarr) | `media` | bazarr @ 0.4.0 | Synced / Healthy |
| [bazarr4k](Application-bazarr4k) | `media` | bazarr @ 0.4.0 | Synced / Healthy |
| [bentopdf](Application-bentopdf) | `bentopdf` | bentopdf @ 0.3.2 | Synced / Healthy |
| [cert-manager](Application-cert-manager) | `cert-manager` | cert-manager @ v1.21.1; charts/cert-manager @ main | Synced / Healthy |
| [cloudflared](Application-cloudflared) | `cloudflare` | cloudflared @ 0.2.2 | Synced / Healthy |
| [cloudnative-pg](Application-cloudnative-pg) | `cloudnative-pg` | cloudnative-pg @ 0.29.0 | Synced / Healthy |
| [csi-driver-nfs](Application-csi-driver-nfs) | `kube-system` | csi-driver-nfs @ 4.13.4 | Synced / Healthy |
| [firefly-iii](Application-firefly-iii) | `firefly-iii` | firefly-iii @ 0.3.0; charts/firefly-iii @ main | Synced / Healthy |
| [flaresolverr](Application-flaresolverr) | `media` | flaresolverr @ 0.2.1 | Synced / Healthy |
| [gateway-api](Application-gateway-api) | `default` | charts/gateway-api @ main | Synced / Healthy |
| [gh-runner-scale-set-controller](Application-gh-runner-scale-set-controller) | `arc-systems` | gha-runner-scale-set-controller (OCI) @ 0.14.0; charts/actions-runner-controller/gha-runner-scale-set-controller @ main | Synced / Healthy |
| [helm-charts-gh-runner-scale-set](Application-helm-charts-gh-runner-scale-set) | `arc-systems` | gha-runner-scale-set (OCI) @ 0.14.0 | Synced / Healthy |
| [homelab-ops-gh-runner-scale-set](Application-homelab-ops-gh-runner-scale-set) | `arc-systems` | gha-runner-scale-set (OCI) @ 0.14.0 | Synced / Healthy |
| [papervault-gh-runner-scale-set](Application-papervault-gh-runner-scale-set) | `arc-systems` | gha-runner-scale-set (OCI) @ 0.14.0 | Synced / Healthy |
| [portfolio-next-gh-runner-scale-set](Application-portfolio-next-gh-runner-scale-set) | `arc-systems` | gha-runner-scale-set (OCI) @ 0.14.0 | Synced / Healthy |
| [portfolio-tracker-gh-runner-scale-set](Application-portfolio-tracker-gh-runner-scale-set) | `arc-systems` | gha-runner-scale-set (OCI) @ 0.14.0 | Synced / Healthy |
| [portfolio-gh-runner-scale-set](Application-portfolio-gh-runner-scale-set) | `arc-systems` | gha-runner-scale-set (OCI) @ 0.14.0 | Synced / Healthy |
| [railwatch-gh-runner-scale-set](Application-railwatch-gh-runner-scale-set) | `arc-systems` | gha-runner-scale-set (OCI) @ 0.14.0 | Synced / Healthy |
| [tech-bytes-playground-gh-runner-scale-set](Application-tech-bytes-playground-gh-runner-scale-set) | `arc-systems` | gha-runner-scale-set (OCI) @ 0.14.0 | Synced / Healthy |
| [ghost](Application-ghost) | `ghost` | ghost @ 0.3.5; charts/ghost @ main | Synced / Healthy |
| [headlamp](Application-headlamp) | `headlamp` | headlamp @ 0.44.0; charts/headlamp @ main | Synced / Healthy |
| [homepage](Application-homepage) | `homepage` | homepage @ 0.4.0 | Synced / Healthy |
| [immich](Application-immich) | `immich` | immich (OCI) @ 0.13.1; charts/immich @ main | Synced / Healthy |
| [kube-prometheus-stack](Application-kube-prometheus-stack) | `monitoring` | kube-prometheus-stack @ 88.0.1; charts/kube-prometheus-stack @ main | Synced / Healthy |
| [loki](Application-loki) | `monitoring` | loki @ 18.7.1 | Synced / Healthy |
| [longhorn](Application-longhorn) | `longhorn-system` | longhorn @ 1.11.1; charts/longhorn @ main | Synced / Healthy |
| [media](Application-media) | `media` | charts/media @ main | Synced / Healthy |
| [metallb](Application-metallb) | `metallb-system` | metallb @ 0.16.1; charts/metallb @ main | Synced / Healthy |
| [metrics-server](Application-metrics-server) | `kube-system` | metrics-server @ 3.14.0 | Synced / Healthy |
| [node-feature-discovery](Application-node-feature-discovery) | `monitoring` | node-feature-discovery @ 0.19.0 | Synced / Healthy |
| [olympus](Application-olympus) | `olympus` | harish2k01/olympus:deploy @ main | Synced / Healthy |
| [portfolio-next](Application-portfolio-next) | `portfolio` | charts/portfolio-next @ main | Synced / Healthy |
| [portfolio-prod](Application-portfolio-prod) | `portfolio` | charts/portfolio-prod @ main | Synced / Healthy |
| [profilarr](Application-profilarr) | `media` | profilarr @ 0.2.2 | Synced / Healthy |
| [prowlarr](Application-prowlarr) | `media` | prowlarr @ 0.5.0 | Synced / Healthy |
| [pve-exporter](Application-pve-exporter) | `monitoring` | pve-exporter @ 0.2.2; charts/pve-exporter @ main | Synced / Healthy |
| [qbittorrent-exporter](Application-qbittorrent-exporter) | `monitoring` | qbittorrent-exporter @ 0.1.2; charts/qbittorrent-exporter @ main | Synced / Healthy |
| [qbittorrent](Application-qbittorrent) | `media` | qbittorrent @ 0.3.2 | Synced / Healthy |
| [radarr](Application-radarr) | `media` | radarr @ 0.5.0 | Synced / Healthy |
| [radarr4k](Application-radarr4k) | `media` | radarr @ 0.5.0 | Synced / Healthy |
| [railwatch](Application-railwatch) | `railwatch` | charts/railwatch @ main | Synced / Healthy |
| [renovate](Application-renovate) | `renovate` | renovate @ 46.138.0; charts/renovate @ main | Synced / Healthy |
| [robusta](Application-robusta) | `monitoring` | robusta @ 0.37.0 | Synced / Healthy |
| [scrutiny](Application-scrutiny) | `monitoring` | scrutiny @ 0.3.2 | Synced / Healthy |
| [sealed-secrets](Application-sealed-secrets) | `kube-system` | sealed-secrets @ 2.19.1 | Synced / Healthy |
| [seerr](Application-seerr) | `media` | seerr @ 0.4.0 | Synced / Healthy |
| [smartctl-exporter](Application-smartctl-exporter) | `monitoring` | charts/smartctl-exporter @ main | Synced / Healthy |
| [sonarqube](Application-sonarqube) | `sonarqube` | sonarqube @ 2026.4.0; charts/sonarqube @ main | Synced / Healthy |
| [sonarr](Application-sonarr) | `media` | sonarr @ 0.4.0 | Synced / Healthy |
| [sonarranime](Application-sonarranime) | `media` | sonarr @ 0.4.0 | Synced / Healthy |
| [speedtest-tracker](Application-speedtest-tracker) | `monitoring` | speedtest-tracker @ 0.3.2; charts/speedtest-tracker @ main | Synced / Healthy |
| [syncthing](Application-syncthing) | `syncthing` | syncthing @ 0.3.2; charts/syncthing @ main | Synced / Healthy |
| [tailscale](Application-tailscale) | `tailscale` | tailscale @ 0.1.8; charts/tailscale @ main | Synced / Healthy |
| [tor-proxy](Application-tor-proxy) | `media` | tor-proxy @ 0.1.3 | Synced / Healthy |
| [traefik](Application-traefik) | `traefik` | traefik @ 41.1.0; charts/traefik @ main | Synced / Healthy |
| [umami](Application-umami) | `umami` | umami @ 0.5.1; charts/umami @ main | Synced / Healthy |
| [uptime-kuma](Application-uptime-kuma) | `monitoring` | uptime-kuma @ 0.3.2; charts/uptime-kuma @ main | Synced / Healthy |
| [vaultwarden](Application-vaultwarden) | `vaultwarden` | vaultwarden @ 0.2.2; charts/vaultwarden @ main | Synced / Healthy |
| [vector](Application-vector) | `monitoring` | vector @ 0.62.1 | Synced / Healthy |
| [verdaccio](Application-verdaccio) | `verdaccio` | verdaccio @ 7.2.0; charts/verdaccio @ main | Synced / Healthy |
| [zot](Application-zot) | `zot` | zot @ 0.1.130; charts/zot @ main | Synced / Healthy |

65 Applications plus the root. Hostname/IP mappings are in [Live network reference](Live-network-reference); the [October audit](Live-cluster-status) records what was running then.

## Retired applications

These Application files were removed on 1 December 2026. Their charts stay in `charts/` for reference; restoring a file under `argocd-apps/` would deploy them again.

| Application | Note |
|---|---|
| external-secrets-operator, hashicorp-vault | Never running; Sealed Secrets is the only Secret path |
| ingress-nginx | Replaced by Traefik's Gateway API routes |
| jellyfin | Runs in an LXC container on the Proxmox host instead |
| grafana-dashboards | Not deployed; Grafana uses kube-prometheus-stack's built-in dashboards |
| portfolio-dev, portfolio-tracker | Retired; portfolio-next and portfolio-prod remain |
