# 🧩 Application guides

Each service guide explains its role, the way it is configured here, its
dependencies and persistent state, then the checks and recovery boundaries for
common failures. Use these chapters to understand or troubleshoot a service.
Chart versions and dated synchronization state are kept in the
[Application catalog](Application-catalog) and [Technical reference](Technical-reference).

## Networking and access

- [adguard-home](Application-adguard-home)
- [adguardhome-sync](Application-adguardhome-sync)
- [traefik](Application-traefik)
- [gateway-api](Application-gateway-api)
- [metallb](Application-metallb)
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
- [alloy](Application-alloy)
- [loki](Application-loki)
- [vector](Application-vector)
- [metrics-server](Application-metrics-server)
- [robusta](Application-robusta)
- [pve-exporter](Application-pve-exporter)
- [qbittorrent-exporter](Application-qbittorrent-exporter)
- [uptime-kuma](Application-uptime-kuma)
- [speedtest-tracker](Application-speedtest-tracker)

## Secrets and certificates

- [sealed-secrets](Application-sealed-secrets)
- [cert-manager](Application-cert-manager)

## Websites, productivity, and personal applications

- [ghost](Application-ghost)
- [immich](Application-immich)
- [firefly-iii](Application-firefly-iii)
- [bentopdf](Application-bentopdf)
- [portfolio-next](Application-portfolio-next)
- [portfolio-prod](Application-portfolio-prod)
- [railwatch](Application-railwatch)
- [olympus](Application-olympus)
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
- [profilarr](Application-profilarr)
- [media: shared library and database](Application-media)

## Cluster operations and delivery

- [argocd](Application-argocd)
- [headlamp](Application-headlamp)
- [homepage](Application-homepage)
- [renovate](Application-renovate)
- [zot: container image cache](Application-zot)
- [verdaccio: npm cache](Application-verdaccio)
- [ARC controller](Application-gh-runner-scale-set-controller)
- [homelab-ops runners](Application-homelab-ops-gh-runner-scale-set)
- [helm-charts runners](Application-helm-charts-gh-runner-scale-set)
- [portfolio runners](Application-portfolio-gh-runner-scale-set)
- [portfolio-next runners](Application-portfolio-next-gh-runner-scale-set)
- [portfolio-tracker runners](Application-portfolio-tracker-gh-runner-scale-set)
- [papervault runners](Application-papervault-gh-runner-scale-set)
- [railwatch runners](Application-railwatch-gh-runner-scale-set)
- [tech-bytes-playground runners](Application-tech-bytes-playground-gh-runner-scale-set)

Jellyfin runs outside Kubernetes, in an LXC container on the Proxmox host; the
[media chapter](Media-services) covers how it fits the pipeline. Retired
Applications are listed in the [catalog](Application-catalog#retired-applications).
