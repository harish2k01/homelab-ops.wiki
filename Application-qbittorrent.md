# ⬇️ qBittorrent — downloads and completed-file handoff

qBittorrent owns the download queue and writes files to the shared NFS tree. Radarr and Sonarr consume its completion state and import from the same `/vault` paths. The browser route exposes administration; torrent peer connectivity is a separate path.

## Connection and storage reference

| Item | Address or setting |
| --- | --- |
| Namespace / workload | `media` / Deployment `qbittorrent` |
| Internal endpoint | `http://qbittorrent.media.svc.cluster.local:8080` |
| Browser access | `https://qbittorrent.k8s.harish2k01.xyz` |
| Configuration | `qbittorrent` Longhorn claim, 128Mi, mounted at `/config` |
| Media | `media-vault-pvc` at `/vault`, read/write; NFS `10.10.10.104:/mnt/MasterPool/Vault` |
| File identity | UID/GID `1000`, pod `fsGroup: 1000` |

## How this deployment is arranged

The client has a 128Mi Longhorn configuration/queue volume and a separate shared NFS media mount. Put save paths under `/vault` and align categories with each importing application. `WEBUI_PORT=8080` configures administration and `TORRENTING_PORT=6881` configures the client listener; only the former is exposed by the captured Service. Accounts and save-path/category choices live in the client UI.

## Automation cannot connect to the client

Use `http://qbittorrent.media.svc.cluster.local:8080` in the download-client settings of each Radarr/Sonarr instance. The internal URL avoids routing application-to-application traffic through browser authentication. Test the connection in that application and inspect the reported error: DNS/timeout points to reachability, while unauthorized points to the configured account or qBittorrent authentication policy.

```sh
kubectl -n media get svc qbittorrent
kubectl -n media get endpointslices -l kubernetes.io/service-name=qbittorrent
kubectl -n media logs deploy/qbittorrent --tail=120
kubectl -n media port-forward svc/qbittorrent 18080:8080
```

Expect an endpoint with port 8080. The last command exposes a temporary localhost-only diagnostic at `http://localhost:18080`; stop it with Ctrl+C. If that works but the hostname does not, inspect HTTPRoute `qbittorrent`, DNS and Traefik rather than resetting the client. Logs can contain transient login details: inspect locally.

## Stalled torrents or no incoming connections

The container config requests torrenting port **6881**, but the captured Service exposes **only TCP 8080**. There is no peer TCP/UDP Service in this deployment to assume is reachable from outside the cluster. Confirm qBittorrent’s network interface, listen port, tracker status and connection indicator in its UI. A healthy Web UI says nothing about incoming peers. If outbound downloads work but incoming connectivity is required, design the TCP/UDP Service and upstream network forwarding explicitly; changing the HTTPRoute cannot carry BitTorrent traffic.

## Files download but Radarr/Sonarr cannot import

Inspect the save path and category for the affected torrent. The file must be placed at a real `/vault/...` path that the importing application can see; categories and automation connections are configured in the applications, not supplied by these values.

```sh
kubectl -n media exec deploy/qbittorrent -- sh -c 'id; df -h /vault /config; ls -ld /vault /vault/Movies /vault/Shows'
kubectl -n media get pvc qbittorrent media-vault-pvc
kubectl -n media describe pod -l app.kubernetes.io/instance=qbittorrent
```

`/vault` should resolve to the shared NFS tree with UID/GID 1000; both claims should be `Bound`. Check the exact torrent directory ownership for permission errors. A stuck NFS mount can affect every downloader/importer; an unavailable `qbittorrent` Longhorn claim affects this client’s settings and queue. The NFS claim’s declared 1Ti capacity is not a reliable free-space reading: use `df` for the mounted export and check TrueNAS if it is full.

The client requests 512Mi memory and has a 1Gi limit. For unexplained restarts, inspect container termination reason in `kubectl -n media describe pod -l app.kubernetes.io/instance=qbittorrent`; `OOMKilled` calls for reviewing active torrent/cache load and memory allocation rather than a network fix.

Sources: [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/qbittorrent.yaml), [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/qbittorrent/values.yaml). Related: [Media services](Media-services), [Live storage reference](Live-storage-reference), [Networking and access](Networking-and-access).
