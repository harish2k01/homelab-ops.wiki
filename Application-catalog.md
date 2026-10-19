# Application catalog

The declared Applications are treated as in use, following the maintainer's description. External Secrets Operator and HashiCorp Vault are configured but not currently used. Versions below are the accepted repository configuration on 19 October 2026.

| Application | Namespace | Chart/source revision | Use | Live Argo CD snapshot |
|---|---|---|---|---|
| [adguard-home](Application-adguard-home) | `adguard-home` | adguard-home @ 0.1.2; manifests/adguard-home @ main | In use | Synced / Healthy |
| [alloy](Application-alloy) | `monitoring` | alloy @ 1.11.0 | In use | Synced / Progressing |
| [argocd](Application-argocd) | `argocd` | argo-cd @ 10.2.2; manifests/argocd @ main | In use | Synced / Healthy |
| [bazarr](Application-bazarr) | `media` | bazarr @ 0.1.2 | In use | Synced / Healthy |
| [bazarr4k](Application-bazarr4k) | `media` | bazarr @ 0.1.2 | In use | Synced / Healthy |
| [bentopdf](Application-bentopdf) | `bentopdf` | bentopdf @ 0.1.3 | In use | Synced / Healthy |
| [cert-manager](Application-cert-manager) | `cert-manager` | cert-manager @ v1.21.1; manifests/cert-manager @ main | In use | Synced / Healthy |
| [cloudflared](Application-cloudflared) | `cloudflare` | cloudflared @ 0.1.1 | In use | Synced / Healthy |
| [cloudnative-pg](Application-cloudnative-pg) | `cloudnative-pg` | cloudnative-pg @ 0.29.0 | In use | Synced / Healthy |
| [csi-driver-nfs](Application-csi-driver-nfs) | `kube-system` | csi-driver-nfs @ 4.13.4 | In use | Synced / Healthy |
| [external-secrets-operator](Application-external-secrets-operator) | `external-secrets-operator` | external-secrets @ 2.8.0; manifests/external-secrets-operator @ main | Configured; not currently used | Not in live Argo inventory |
| [firefly-iii](Application-firefly-iii) | `firefly-iii` | firefly-iii @ 0.1.3; manifests/firefly-iii @ main | In use | Synced / Healthy |
| [flaresolverr](Application-flaresolverr) | `media` | flaresolverr @ 0.1.2 | In use | Synced / Healthy |
| [gateway-api](Application-gateway-api) | `default` | charts/gateway-api @ main | In use | Synced / Healthy |
| [gh-runner-scale-set-controller](Application-gh-runner-scale-set-controller) | `arc-systems` | OCI @ 0.14.0; manifests/actions-runner-controller @ main | In use | Synced / Healthy |
| [ghost](Application-ghost) | `ghost` | ghost @ 0.2.3; manifests/ghost @ main | In use | Synced / Healthy |
| [grafana-dashboards](Application-grafana-dashboards) | `monitoring` | charts/grafana-dashboards @ main | In use | Not in live Argo inventory |
| [hashicorp-vault](Application-hashicorp-vault) | `hashicorp-vault` | vault @ 0.34.0; manifests/hashicorp-vault @ main | Configured; not currently used | Not in live Argo inventory |
| [headlamp](Application-headlamp) | `headlamp` | headlamp @ 0.44.0; manifests/headlamp @ main | In use | Synced / Healthy |
| [helm-charts-gh-runner-scale-set](Application-helm-charts-gh-runner-scale-set) | `arc-systems` | OCI @ 0.14.0 | In use | Synced / Healthy |
| [homelab-ops-gh-runner-scale-set](Application-homelab-ops-gh-runner-scale-set) | `arc-systems` | OCI @ 0.14.0 | In use | Synced / Healthy |
| [homepage](Application-homepage) | `homepage` | homepage @ 0.1.0 | In use | Synced / Healthy |
| [immich](Application-immich) | `immich` | OCI @ 0.13.1; manifests/immich @ main | In use | Synced / Healthy |
| [infra](Application-infra) | `argocd` | infra @ main | In use | Synced / Healthy |
| [ingress-nginx](Application-ingress-nginx) | `ingress-nginx` | ingress-nginx @ 4.15.1 | In use | Not in live Argo inventory |
| [jellyfin](Application-jellyfin) | `media` | jellyfin @ 0.1.2 | In use | Not in live Argo inventory |
| [kube-prometheus-stack](Application-kube-prometheus-stack) | `monitoring` | kube-prometheus-stack @ 88.0.1; manifests/kube-prometheus-stack @ main | In use | Synced / Healthy |
| [loki](Application-loki) | `monitoring` | loki @ 18.7.1 | In use | Synced / Healthy |
| [longhorn](Application-longhorn) | `longhorn-system` | longhorn @ 1.11.1; manifests/longhorn @ main | In use | Synced / Healthy |
| [metallb](Application-metallb) | `metallb-system` | metallb @ 0.16.1; manifests/metallb @ main | In use | Synced / Healthy |
| [node-feature-discovery](Application-node-feature-discovery) | `monitoring` | node-feature-discovery @ 0.19.0 | In use | Synced / Healthy |
| [papervault-gh-runner-scale-set](Application-papervault-gh-runner-scale-set) | `arc-systems` | OCI @ 0.14.0 | In use | Synced / Healthy |
| [portfolio-dev](Application-portfolio-dev) | `portfolio` | charts/portfolio-dev @ main | In use | Synced / Healthy |
| [portfolio-gh-runner-scale-set](Application-portfolio-gh-runner-scale-set) | `arc-systems` | OCI @ 0.14.0 | In use | Synced / Healthy |
| [portfolio-next](Application-portfolio-next) | `portfolio` | portfolio-next @ 0.1.0 | In use | Synced / Healthy |
| [portfolio-next-gh-runner-scale-set](Application-portfolio-next-gh-runner-scale-set) | `arc-systems` | OCI @ 0.14.0 | In use | Synced / Healthy |
| [portfolio-prod](Application-portfolio-prod) | `portfolio` | charts/portfolio-prod @ main | In use | Synced / Healthy |
| [portfolio-tracker](Application-portfolio-tracker) | `portfolio-tracker` | portfolio-tracker @ 0.1.0 | In use | Not in live Argo inventory |
| [portfolio-tracker-gh-runner-scale-set](Application-portfolio-tracker-gh-runner-scale-set) | `arc-systems` | OCI @ 0.14.0 | In use | Synced / Healthy |
| [prowlarr](Application-prowlarr) | `media` | prowlarr @ 0.1.2 | In use | Synced / Healthy |
| [pve-exporter](Application-pve-exporter) | `monitoring` | pve-exporter @ 0.1.0; manifests/pve-exporter @ main | In use | Synced / Healthy |
| [qbittorrent](Application-qbittorrent) | `media` | qbittorrent @ 0.1.2 | In use | Synced / Healthy |
| [qbittorrent-exporter](Application-qbittorrent-exporter) | `monitoring` | qbittorrent-exporter @ 0.1.0; manifests/qbittorrent-exporter @ main | In use | Synced / Healthy |
| [radarr](Application-radarr) | `media` | radarr @ 0.1.2 | In use | Synced / Healthy |
| [radarr4k](Application-radarr4k) | `media` | radarr @ 0.1.2 | In use | Synced / Healthy |
| [railwatch-gh-runner-scale-set](Application-railwatch-gh-runner-scale-set) | `arc-systems` | OCI @ 0.14.0 | In use | Synced / Healthy |
| [renovate](Application-renovate) | `renovate` | renovate @ 46.138.0; manifests/renovate @ main | In use | Synced / Healthy |
| [robusta](Application-robusta) | `monitoring` | robusta @ 0.37.0 | In use | Synced / Healthy |
| [scrutiny](Application-scrutiny) | `monitoring` | scrutiny @ 0.2.2 | In use | Synced / Healthy |
| [sealed-secrets](Application-sealed-secrets) | `kube-system` | sealed-secrets @ 2.19.1 | In use | Synced / Healthy |
| [seerr](Application-seerr) | `media` | seerr @ 0.1.2 | In use | Synced / Healthy |
| [smartctl-exporter](Application-smartctl-exporter) | `monitoring` | charts/smartctl-exporter @ main; manifests/smartctl-exporter @ main | In use | Synced / Healthy |
| [sonarqube](Application-sonarqube) | `sonarqube` | sonarqube @ 2026.4.0; manifests/sonarqube @ main | In use | Synced / Healthy |
| [sonarr](Application-sonarr) | `media` | sonarr @ 0.1.2 | In use | Synced / Healthy |
| [sonarranime](Application-sonarranime) | `media` | sonarr @ 0.1.2 | In use | Synced / Healthy |
| [speedtest-tracker](Application-speedtest-tracker) | `monitoring` | speedtest-tracker @ 0.1.3; manifests/speedtest-tracker @ main | In use | Synced / Healthy |
| [syncthing](Application-syncthing) | `syncthing` | syncthing @ 0.1.0; manifests/syncthing @ main | In use | Synced / Healthy |
| [tailscale](Application-tailscale) | `tailscale` | tailscale @ 0.1.1; manifests/tailscale @ main | In use | Synced / Healthy |
| [tech-bytes-playground-gh-runner-scale-set](Application-tech-bytes-playground-gh-runner-scale-set) | `arc-systems` | OCI @ 0.14.0 | In use | Synced / Healthy |
| [tor-proxy](Application-tor-proxy) | `media` | tor-proxy @ 0.1.2 | In use | Synced / Healthy |
| [traefik](Application-traefik) | `traefik` | traefik @ 41.1.0; manifests/traefik @ main | In use | Synced / Healthy |
| [umami](Application-umami) | `umami` | umami @ 0.1.0; manifests/umami @ main | In use | Synced / Healthy |
| [uptime-kuma](Application-uptime-kuma) | `monitoring` | uptime-kuma @ 0.1.2; manifests/uptime-kuma @ main | In use | Synced / Healthy |
| [vaultwarden](Application-vaultwarden) | `vaultwarden` | vaultwarden @ 0.1.1; manifests/vaultwarden @ main | In use | Synced / Healthy |

Live inventory checked **19 October 2026, 17:16 IST**: 58 Argo CD Applications. Absent declarations and live services outside this catalog are explained in [Live cluster status](Live-cluster-status). Hostname/IP mappings are in [Live network reference](Live-network-reference).
