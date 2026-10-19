# Media services

## Shared storage and application roles

The media stack runs in namespace `media`. Its shared `media-vault-pvc` is an explicitly bound ReadWriteMany NFS claim supplied by the `infra` Application. Application configuration databases are separate, generally small Longhorn claims. Keeping the configuration database separate from the media library lets the applications share files without sharing their internal application databases.

| Application | Role and integration |
| --- | --- |
| Seerr | Request and discovery interface for the media ecosystem |
| Prowlarr | Indexer management for the automation applications |
| Radarr / Radarr4k | Separate movie automation instances |
| Sonarr / Sonarranime | Separate series automation instances |
| Bazarr / Bazarr4k | Separate subtitle automation instances |
| qBittorrent | Download client; shared library/download filesystem access |
| FlareSolverr | Helper endpoint available to compatible indexer integrations |
| Tor proxy | Separate proxy workload available to configured clients |
| Jellyfin | Library indexing, streaming, and hardware-assisted media processing |
| qBittorrent exporter | Exposes authenticated client telemetry to the monitoring stack |

The ordinary automation path is request → automation application → configured indexer/download client → completed files on shared storage → library import → Jellyfin playback. The repository deploys these components and their storage/network access. API keys, root folders, profiles, indexers, client connections, and request-to-library settings can live in application databases or be configured through their UIs. Component presence alone does not prove every possible cross-application integration has been configured.

## Path consistency

qBittorrent, Radarr, Radarr4k, Sonarr, Sonarranime, Bazarr, and Bazarr4k mount the same media claim read/write at `/vault`. The common container path avoids unnecessary remote path mappings when each application's own configuration uses matching paths. Many of these containers run with UID/GID 1000, so NFS ownership and permissions must permit the intended reads, writes, renames, and imports.

Jellyfin mounts that same claim read-only and exposes selected subdirectories as `/data/english`, `/data/english-uhd`, `/data/tamil`, `/data/tamil-uhd`, `/tv`, `/anime`, and `/data/music`. Its writable configuration is a separate 32 GiB Longhorn claim. Jellyfin also mounts host `/dev/dri` for hardware acceleration. Device availability, access permissions, driver support, and Jellyfin's own playback configuration determine whether a particular transcode actually uses hardware.

The qBittorrent values set Web UI port 8080 and torrenting port 6881. A Web UI route does not establish externally reachable peer connectivity on the torrenting port; service protocol, router/NAT behavior, and client settings have separate roles.

## Diagnosing an import or playback failure

First identify the stage: discovery, download, import, library scan, or playback. If a download succeeds but import fails, compare the exact completed-download path reported by the client with the path visible to the importing application, then inspect ownership and permissions. If the library imports but Jellyfin cannot see it, compare Jellyfin's subPath mounts and configured library locations. Read-only Jellyfin access is intentional; repair or organize files through the appropriate writable path.

```sh
kubectl -n media get pods,service,pvc
kubectl -n media get httproute
kubectl -n media describe pvc media-vault-pvc
kubectl -n media describe pod <affected-pod>
kubectl -n media logs <affected-pod> --tail=100
```

Review application logs locally because URLs and account-specific details may appear in them. For transcoding, inspect the active playback/transcode report and pod device availability; a mounted `/dev/dri` is only one prerequisite. For absent qBittorrent metrics, inspect exporter authentication and Prometheus discovery independently of whether the client is downloading.

Sources: [media volume](https://github.com/harish2k01/homelab-ops/tree/main/infra/media), [Jellyfin values](https://github.com/harish2k01/homelab-ops/blob/main/charts/jellyfin/values.yaml), [qBittorrent values](https://github.com/harish2k01/homelab-ops/blob/main/charts/qbittorrent/values.yaml), [Sonarr values](https://github.com/harish2k01/homelab-ops/blob/main/charts/sonarr/values.yaml), [Radarr values](https://github.com/harish2k01/homelab-ops/blob/main/charts/radarr/values.yaml), [Bazarr values](https://github.com/harish2k01/homelab-ops/blob/main/charts/bazarr/values.yaml), [application catalog](Application-catalog).
