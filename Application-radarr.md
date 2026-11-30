# 🎬 Radarr — movie selection and import

Radarr manages the ordinary movie library: it searches through configured indexers, sends selected releases to qBittorrent, then imports completed files from the shared filesystem. This instance has its own databases, separate from `radarr4k`. Check the instance selected by Seerr before investigating a missing request.

## Connection and storage reference

| Item | Address or setting |
| --- | --- |
| Namespace / workload | `media` / Deployment `radarr` |
| Internal endpoint | `http://radarr.media.svc.cluster.local:7878` |
| Browser access | `https://radarr.k8s.harish2k01.xyz` |
| Configuration | `radarr` Longhorn claim, 512Mi, mounted at `/config`: settings file, logs and the app's own backups |
| Database | `radarr-main` and `radarr-log` on the shared [media-postgres](Application-media) cluster, role and Secret `media-postgres-radarr` |
| Media | `media-vault-pvc` at `/vault`, read/write; NFS `10.10.10.104:/mnt/MasterPool/Vault` |
| File identity | UID/GID `1000`, pod `fsGroup: 1000` |

## How this deployment is arranged

The main movie instance has its own PostgreSQL databases. Set its root folders to the intended ordinary-quality movie directories under `/vault/Movies`; keep those selections separate from Radarr4k. Prowlarr application synchronization supplies indexers only when connected in the UI, and qBittorrent must be added as a download client with its appropriate category. The chart supplies access to the files without choosing those folders or profiles.

## A request never appears or a search finds nothing

1. Open `Movies` in this instance. If the title is absent, check Seerr’s configured target server, selected profile and root folder. A successful HTTP connection to Seerr does not mean the request reached this database.
2. If the title exists, inspect its monitoring state and perform an interactive search. An unmonitored title or rejected quality/language profile is an application decision.
3. In Settings → Indexers, run the connection test. Prowlarr is `http://prowlarr.media.svc.cluster.local:9696`; check [Prowlarr](Application-prowlarr) if indexers are missing or unavailable. API keys must match this specific instance.

## Download completes but import fails

The download client is `http://qbittorrent.media.svc.cluster.local:8080`. Its completed-download path must also exist under `/vault` in this pod. Read the exact path from Activity → Queue → warning details and compare it with qBittorrent’s save path. Do not assume a path under `/downloads` exists here.

```sh
kubectl -n media get pods -l app.kubernetes.io/instance=radarr
kubectl -n media exec deploy/radarr -- sh -c 'id; df -h /vault /config; ls -ld /vault /vault/Movies; test -r /vault && echo media-readable; test -w /vault && echo media-writable'
kubectl -n media exec deploy/qbittorrent -- sh -c 'id; ls -ld /vault /vault/Movies'
kubectl -n media logs deploy/radarr --tail=150
```

Both pods should see the same directory tree and UID/GID 1000. `media-readable` and `media-writable` establish access to the mount root; check the actual completed-file parent directory too. A root-level test can pass while a nested directory has the wrong ownership. `Permission denied` during rename/import points to NFS ownership or directory permissions; a nonexistent path points to save-path/root-folder configuration. Compare the original file path before adding remote path mappings, because both applications already share `/vault`.

If a torrent is still seeding, import may use hardlinks or copy behavior according to application settings. Shared claim access permits this layout but does not prove hardlinking is enabled. Do not delete the source download to clear the warning.

## UI fails or configuration disappears

```sh
kubectl -n media get svc radarr
kubectl -n media get endpointslices -l kubernetes.io/service-name=radarr
kubectl -n media get pvc radarr media-vault-pvc
kubectl -n media describe pod -l app.kubernetes.io/instance=radarr
```

Expect a ready endpoint on port 7878 and both claims `Bound`. No endpoint means inspect readiness, restarts and events before changing the HTTPRoute. A mount/attach error on `radarr` concerns its Longhorn settings claim (the library data is in PostgreSQL); a mount error on `media-vault-pvc` concerns the shared NFS export. An empty setup wizard after a restart warrants checking `/config` and the original claim before entering settings again. See [Storage and databases](Storage-and-databases) for the storage branch.

Sources: [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/radarr.yaml), [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/radarr/values.yaml). Related: [Media services](Media-services), [Live storage reference](Live-storage-reference), [Networking and access](Networking-and-access).
