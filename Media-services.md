# 🎬 Media services — follow a request to playback

The stack runs in namespace `media`. The most useful way to debug it is to identify where a title stops moving: request, indexer search, download, import, subtitles, library scan or playback. A ready pod at a later stage cannot repair a failed earlier handoff.

Read this chapter first, then follow [Seerr](Application-seerr) → [Prowlarr](Application-prowlarr) → [qBittorrent](Application-qbittorrent) → the relevant [movie](Application-radarr) or [series](Application-sonarr) importer → [Bazarr](Application-bazarr) → Jellyfin. Use the separate 4K/anime guides when that instance owns the title.

```mermaid
flowchart LR
  User[Request] --> Seerr
  Seerr --> Arr[Radarr / Radarr4k / Sonarr / Sonarranime]
  Prowlarr -->|Indexer definitions and searches| Arr
  FlareSolverr -. Optional configured proxy .-> Prowlarr
  Arr -->|Release sent to client| QB[qBittorrent]
  QB -->|Writes downloads at /vault| NFS[Shared NFS media]
  Arr -->|Imports into library at /vault| NFS
  Arr -. Library inventory .-> Bazarr[Bazarr / Bazarr4k]
  Bazarr -->|Writes subtitle sidecars| NFS
  NFS -->|NFS export| Jellyfin[Jellyfin: LXC on Proxmox, outside Kubernetes]
  Profilarr -. Quality profiles and custom formats .-> Arr
```

The arrows show the intended application workflow, which must be connected in each service’s UI; Kubernetes confirms the workload, Service and mount layer. The shared NFS paths are declared and mounted for the running automation apps. Jellyfin is not part of the cluster: it runs in an LXC container on the Proxmox host (Ryzen 5 5600G) and reads the same NAS library. [Profilarr](Application-profilarr) pushes quality profiles and custom formats into the *arr apps.

## Pipeline and service addresses

| Stage | Component and internal endpoint | Check first |
| --- | --- | --- |
| Request | [Seerr](Application-seerr), `seerr.media.svc.cluster.local:5055` | Target server, root folder, profile and request error |
| Indexer search | [Prowlarr](Application-prowlarr), `prowlarr.media.svc.cluster.local:9696` | Interactive search, indexer tests and application sync |
| Optional challenge helper | [FlareSolverr](Application-flaresolverr), `flaresolverr.media.svc.cluster.local:8191` | Proxy tags and request logs; no public route |
| Movie automation | [Radarr](Application-radarr) / [Radarr 4K](Application-radarr4k), service `radarr` / `radarr4k`, port 7878 | Queue warning, completed path and profile rejection |
| Series automation | [Sonarr](Application-sonarr) / [Sonarr Anime](Application-sonarranime), service `sonarr` / `sonarranime`, port 8989 | Episode match, queue warning and root folder |
| Download | [qBittorrent](Application-qbittorrent), `qbittorrent.media.svc.cluster.local:8080` | Client connection, category, save path and tracker state |
| Subtitles | [Bazarr](Application-bazarr) / [Bazarr 4K](Application-bazarr4k), service `bazarr` / `bazarr4k`, port 6767 | Library connection, language profile and file permissions |
| Quality profiles | [Profilarr](Application-profilarr), `profilarr.k8s.harish2k01.xyz` | Last sync result per *arr instance |
| Playback | Jellyfin, LXC container on the Proxmox host (outside Kubernetes) | Library path on the NAS, transcoding on the host |

UI-managed credentials, API connections, profiles and root folders are stored in each application's PostgreSQL database on the shared [media-postgres](Application-media) cluster. Their actual selected values were not inspected by querying Kubernetes. Each runbook explains where to check them without publishing credentials.

## Shared storage: the path that must agree

`media-vault-pv` is a static NFS CSI volume using **10.10.10.104:/mnt/MasterPool/Vault**. It binds to `media/media-vault-pvc`, requests 1Ti, uses ReadWriteMany with an empty storage class, and has reclaim policy **Retain**. The 1Ti declaration is not a measurement of remaining space on TrueNAS.

qBittorrent, both Radarr instances, both Sonarr instances and both Bazarr instances mount that claim read/write at `/vault`. Their configured UID/GID and fsGroup are 1000. A download path `/vault/...` should refer to the same file in every one of those pods. A remote-path mapping is not normally needed when both applications already use that path. The application-specific root folder, download category and save directory still need to agree.

Prowlarr, Seerr and FlareSolverr do not need the shared media mount. Settings files live on individual Longhorn claims (`/config` for most apps, `/app/config` for Seerr) and library data in media-postgres, so a broken settings volume, a database outage and a broken NFS export have different symptoms and recovery paths.

## Download succeeded, import failed

1. Read the exact completed file path and warning in the importing app’s queue.
2. Find the same torrent in qBittorrent and compare its actual save path/category.
3. Inspect that directory in both pods, then inspect the destination root folder. Do not start with a blind permission change or remove the torrent.

```sh
kubectl -n media get pods,svc,pvc
kubectl -n media describe pvc media-vault-pvc
kubectl get pv media-vault-pv
kubectl -n media exec deploy/qbittorrent -- sh -c 'id; df -h /vault; ls -ld /vault /vault/Movies /vault/Shows'
kubectl -n media exec deploy/radarr -- sh -c 'id; ls -ld /vault /vault/Movies'
kubectl -n media logs deploy/radarr --tail=150
```

Use `deploy/radarr4k`, `deploy/sonarr` or `deploy/sonarranime` for the affected importer. Claims should be `Bound`; both containers should see the same file tree with UID/GID 1000. Check the specific file’s parent directory because readable mount roots do not establish nested write/rename access. Missing paths indicate path configuration or directory naming; permission failures indicate NFS ownership/ACLs; `FailedMount` across several apps points to the NFS server/export or CSI path. Follow [Live storage reference](Live-storage-reference) for server/export details.

## Browser failure versus application failure

The internal browser hostnames use `*.k8s.harish2k01.xyz`, with HTTPRoutes attached to `traefik/traefik-gateway`, section `websecure`. They are not the public `*.harish2k01.xyz` exposure path. For example, `radarr-4k.k8s.harish2k01.xyz` routes to Service `radarr4k`, and `jellyseerr.k8s.harish2k01.xyz` routes to Service `seerr`.

```sh
kubectl -n media get httproute
kubectl -n media describe httproute radarr
kubectl -n media get endpointslices -l kubernetes.io/service-name=radarr
kubectl -n media port-forward svc/radarr 17878:7878
```

An accepted route with resolved references still needs a ready Service endpoint. If `http://localhost:17878` works while the hostname fails, follow DNS/TLS/Gateway checks in [Networking and access](Networking-and-access). If localhost fails too, inspect the pod/configuration volume first. Port-forward remains localhost-only and runs until Ctrl+C.

qBittorrent's TCP 8080 Service is only the Web UI: the captured deployment has no peer TCP/UDP 6881 Service. Incoming torrent connectivity needs its own network design. FlareSolverr has no HTTPRoute, and Tor is a separate SOCKS helper at `tor-proxy.media.svc.cluster.local:9150`; the application UIs decide whether those helpers are used.

## Recovery boundaries

Preserve the original `/config` claim when a setup wizard unexpectedly appears; replacing it can lose accounts, library settings, indexer definitions and request history while media files remain intact. NFS media and Longhorn configuration also need separate backup coverage. Retain policy protects against automatic PV deletion, not accidental file deletion or loss of the NFS server. See [Storage and databases](Storage-and-databases) and the individual runbook before changing storage.

Sources: [media PV](https://github.com/harish2k01/homelab-ops/blob/main/charts/media/media-vault-pv.yaml), [media PVC](https://github.com/harish2k01/homelab-ops/blob/main/charts/media/media-vault-pvc.yaml), [media chart values](https://github.com/harish2k01/homelab-ops/tree/main/charts), [application catalog](Application-catalog).
