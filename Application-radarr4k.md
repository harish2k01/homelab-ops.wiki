# 🎬 Radarr 4K — separate UHD movie pipeline

Radarr manages the UHD movie library: it searches through configured indexers, sends selected releases to qBittorrent, then imports completed files from the shared filesystem. Keep quality profiles and the root folder separate from the ordinary Radarr instance. A request sent to Radarr instead of Radarr4k will use the other instance’s profiles and download history.

## Connection and storage reference

| Item | Address or setting |
| --- | --- |
| Namespace / workload | `media` / Deployment `radarr4k` |
| Internal endpoint | `http://radarr4k.media.svc.cluster.local:7878` |
| Browser access | `https://radarr-4k.k8s.harish2k01.xyz` |
| Configuration | `radarr4k` Longhorn claim, 512Mi, mounted at `/config`: settings file, logs and the app's own backups |
| Database | `radarr4k-main` and `radarr4k-log` on the shared [media-postgres](Application-media) cluster, role and Secret `media-postgres-radarr4k` |
| Media | `media-vault-pvc` at `/vault`, read/write; NFS `10.10.10.104:/mnt/MasterPool/Vault` |
| File identity | UID/GID `1000`, pod `fsGroup: 1000` |

## How this deployment is arranged

Separate PostgreSQL databases keep UHD selection, profiles, history and monitoring independent of ordinary Radarr. Choose the UHD root folders under `/vault/Movies`, then connect this instance separately in Prowlarr and Seerr. Use the `radarr4k` Service name internally even though its browser hostname contains `radarr-4k`.

## A request never appears or a search finds nothing

1. Open `Movies` in this instance. If the title is absent, check Seerr’s configured target server, selected profile and root folder. A successful HTTP connection to Seerr does not mean the request reached this database.
2. If the title exists, inspect its monitoring state and perform an interactive search. An unmonitored title or rejected quality/language profile is an application decision.
3. In Settings → Indexers, run the connection test. Prowlarr is `http://prowlarr.media.svc.cluster.local:9696`; check [Prowlarr](Application-prowlarr) if indexers are missing or unavailable. API keys must match this specific instance.

## Download completes but import fails

The download client is `http://qbittorrent.media.svc.cluster.local:8080`. Its completed-download path must also exist under `/vault` in this pod. Read the exact path from Activity → Queue → warning details and compare it with qBittorrent’s save path. Do not assume a path under `/downloads` exists here.

```sh
kubectl -n media get pods -l app.kubernetes.io/instance=radarr4k
kubectl -n media exec deploy/radarr4k -- sh -c 'id; df -h /vault /config; ls -ld /vault /vault/Movies; test -r /vault && echo media-readable; test -w /vault && echo media-writable'
kubectl -n media exec deploy/qbittorrent -- sh -c 'id; ls -ld /vault /vault/Movies'
kubectl -n media logs deploy/radarr4k --tail=150
```

Both pods should see the same directory tree and UID/GID 1000. `media-readable` and `media-writable` establish access to the mount root; check the actual completed-file parent directory too. A root-level test can pass while a nested directory has the wrong ownership. `Permission denied` during rename/import points to NFS ownership or directory permissions; a nonexistent path points to save-path/root-folder configuration. Compare the original file path before adding remote path mappings, because both applications already share `/vault`.

If a torrent is still seeding, import may use hardlinks or copy behavior according to application settings. Shared claim access permits this layout but does not prove hardlinking is enabled. Do not delete the source download to clear the warning.

## UI fails or configuration disappears

```sh
kubectl -n media get svc radarr4k
kubectl -n media get endpointslices -l kubernetes.io/service-name=radarr4k
kubectl -n media get pvc radarr4k media-vault-pvc
kubectl -n media describe pod -l app.kubernetes.io/instance=radarr4k
```

Expect a ready endpoint on port 7878 and both claims `Bound`. No endpoint means inspect readiness, restarts and events before changing the HTTPRoute. A mount/attach error on `radarr4k` concerns its Longhorn settings claim (the library data is in PostgreSQL); a mount error on `media-vault-pvc` concerns the shared NFS export. An empty setup wizard after a restart warrants checking `/config` and the original claim before entering settings again. See [Storage and databases](Storage-and-databases) for the storage branch.

Sources: [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/radarr4k.yaml), [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/radarr4k/values.yaml). Related: [Media services](Media-services), [Live storage reference](Live-storage-reference), [Networking and access](Networking-and-access).
