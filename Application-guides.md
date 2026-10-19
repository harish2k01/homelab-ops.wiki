# 🧩 Application guides

Each service guide explains its role, the way it is configured here, its
dependencies and persistent state, then the checks and recovery boundaries for
common failures. Use these chapters to understand or troubleshoot a service.
Chart versions and dated synchronization state are kept in the
[Application catalog](Application-catalog) and [Technical reference](Technical-reference).

## Networking and access

- [adguard-home](Application-adguard-home)
- [traefik](Application-traefik)
- [gateway-api](Application-gateway-api)
- [metallb](Application-metallb)
- [ingress-nginx](Application-ingress-nginx)
- [cloudflared](Application-cloudflared)
- [tailscale](Application-tailscale)
- [tor-proxy](Application-tor-proxy)

## Storage, databases, and hardware

- [longhorn](Application-longhorn)
- [csi-driver-nfs](Application-csi-driver-nfs)
- [cloudnative-pg](Application-cloudnative-pg)
- [node-feature-discovery](Application-node-feature-discovery)
- [smartctl-exporter](Application-smartctl-exporter)
- [scrutiny](Application-scrutiny)

## Metrics, logs, and availability

- [kube-prometheus-stack](Application-kube-prometheus-stack)
- [grafana-dashboards](Application-grafana-dashboards)
- [alloy](Application-alloy)
- [loki](Application-loki)
- [robusta](Application-robusta)
- [pve-exporter](Application-pve-exporter)
- [qbittorrent-exporter](Application-qbittorrent-exporter)
- [uptime-kuma](Application-uptime-kuma)
- [speedtest-tracker](Application-speedtest-tracker)

## Secrets and certificates

- [sealed-secrets](Application-sealed-secrets)
- [cert-manager](Application-cert-manager)
- [external-secrets-operator](Application-external-secrets-operator)
- [hashicorp-vault](Application-hashicorp-vault)

## Websites, productivity, and personal applications

- [ghost](Application-ghost)
- [immich](Application-immich)
- [firefly-iii](Application-firefly-iii)
- [bentopdf](Application-bentopdf)
- [portfolio-next](Application-portfolio-next)
- [portfolio-dev](Application-portfolio-dev)
- [portfolio-prod](Application-portfolio-prod)
- [portfolio-tracker](Application-portfolio-tracker)
- [sonarqube](Application-sonarqube)
- [syncthing](Application-syncthing)
- [umami](Application-umami)
- [vaultwarden](Application-vaultwarden)

## Media services

- [seerr](Application-seerr)
- [prowlarr](Application-prowlarr)
- [flaresolverr](Application-flaresolverr)
- [qbittorrent](Application-qbittorrent)
- [radarr](Application-radarr)
- [radarr4k](Application-radarr4k)
- [sonarr](Application-sonarr)
- [sonarranime](Application-sonarranime)
- [bazarr](Application-bazarr)
- [bazarr4k](Application-bazarr4k)
- [jellyfin](Application-jellyfin)

## Cluster operations and delivery

- [argocd](Application-argocd)
- [headlamp](Application-headlamp)
- [homepage](Application-homepage)
- [infra](Application-infra)
- [renovate](Application-renovate)
- [ARC controller](Application-gh-runner-scale-set-controller)
- [homelab-ops runners](Application-homelab-ops-gh-runner-scale-set)
- [helm-charts runners](Application-helm-charts-gh-runner-scale-set)
- [portfolio runners](Application-portfolio-gh-runner-scale-set)
- [portfolio-next runners](Application-portfolio-next-gh-runner-scale-set)
- [portfolio-tracker runners](Application-portfolio-tracker-gh-runner-scale-set)
- [papervault runners](Application-papervault-gh-runner-scale-set)
- [railwatch runners](Application-railwatch-gh-runner-scale-set)
- [tech-bytes-playground runners](Application-tech-bytes-playground-gh-runner-scale-set)

For services deployed by other application repositories, use the shared platform
chapters for their Kubernetes dependencies. The live references also cover
PaperVault's PostgreSQL cluster and RailWatch's database-backup job; those resources
are not additional Applications declared in this repository.
