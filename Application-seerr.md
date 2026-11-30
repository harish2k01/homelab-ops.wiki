# 🎟️ Seerr — requests and automation handoff

Seerr is the request front end at the historical hostname `jellyseerr`. It sends approved requests to configured Radarr/Sonarr servers; it does not itself download or import files. Its requests and settings live in the `seerr` database on media-postgres; its 128Mi claim contains the application’s own settings and request state.

## Connection and storage reference

| Item | Address or setting |
| --- | --- |
| Namespace / workload | `media` / Deployment `seerr` |
| Internal endpoint | `http://seerr.media.svc.cluster.local:5055` |
| Browser access | `https://jellyseerr.k8s.harish2k01.xyz` |
| Configuration | `seerr` Longhorn claim, 128Mi, mounted at `/app/config`: settings file, logs and the app's own backups |
| Database | `seerr` on the shared [media-postgres](Application-media) cluster, role and Secret `media-postgres-seerr` |

## How this deployment is arranged

The historical `jellyseerr` hostname points to the `seerr` Service. Its 128Mi claim is mounted at **`/app/config`**, unlike the `/config` path used by most of the media apps. Configure the media-server connection and separate automation targets in the UI, including their default profiles/root folders; Helm deploys the front end without entering those settings.

## Request approved but nothing downloads

Open the request details and determine which automation instance received it. Then look for that title in the target Radarr/Sonarr UI. If absent, inspect Seerr’s server connection test and logs. If present, continue in the relevant [Radarr](Application-radarr), [Radarr 4K](Application-radarr4k), [Sonarr](Application-sonarr), or [Sonarr Anime](Application-sonarranime) runbook rather than resubmitting the request.

| Server | Internal URL to check in Seerr |
| --- | --- |
| Main movies | `http://radarr.media.svc.cluster.local:7878` |
| UHD movies | `http://radarr4k.media.svc.cluster.local:7878` |
| Main series | `http://sonarr.media.svc.cluster.local:8989` |
| Anime | `http://sonarranime.media.svc.cluster.local:8989` |

Verify the selected default server, quality profile, root folder and any 4K selection in Seerr. These settings are not populated by Helm values. A connection test can pass while a request uses an unintended profile or instance.

```sh
kubectl -n media logs deploy/seerr --tail=150
kubectl -n media get svc seerr radarr radarr4k sonarr sonarranime
kubectl -n media get endpointslices -l kubernetes.io/service-name=seerr
```

Expect a ready Seerr endpoint on 5055. Read the target-server error around the failed request: authorization failures require checking that target’s API key locally; missing root folders/profiles require correcting the selected target settings. Do not print keys in diagnostic commands.

## Media-server login, availability or library status is wrong

Check the media-server URL configured inside Seerr and test it from Seerr’s settings. Jellyfin runs outside Kubernetes, in an LXC container on the Proxmox host, so Seerr must use that host's address rather than a cluster Service name; do not assume `jellyfin.media.svc.cluster.local` currently resolves. If Seerr uses a different Jellyfin server, follow that configured endpoint. Library scans and availability synchronization are application tasks, separate from Kubernetes readiness.

## Front end fails or requests disappear

```sh
kubectl -n media get pods -l app.kubernetes.io/instance=seerr
kubectl -n media get pvc seerr
kubectl -n media exec deploy/seerr -- sh -c 'df -h /app/config; ls -ld /app/config'
kubectl -n media port-forward svc/seerr 15055:5055
```

Expect the claim `Bound` and `/app/config` mounted with free space. Test `http://localhost:15055` while port-forward runs. If it works, investigate HTTPRoute `seerr` and hostname `jellyseerr.k8s.harish2k01.xyz`; if not, inspect pod logs/readiness and the configuration volume. Preserve the original claim when investigating missing request history.

Sources: [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/seerr.yaml), [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/seerr/values.yaml). Related: [Media services](Media-services), [Live storage reference](Live-storage-reference), [Networking and access](Networking-and-access).
