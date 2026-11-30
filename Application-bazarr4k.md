# 💬 Bazarr 4K — subtitles for the UHD library

Bazarr matches existing library files with configured subtitle providers and writes subtitle sidecars beside the media. `bazarr4k` has its own database (`bazarr4k` on media-postgres) and 128Mi settings claim; changing the other Bazarr instance will not repair this one.

## Connection and storage reference

| Item | Address or setting |
| --- | --- |
| Namespace / workload | `media` / Deployment `bazarr4k` |
| Internal endpoint | `http://bazarr4k.media.svc.cluster.local:6767` |
| Browser access | `https://bazarr-4k.k8s.harish2k01.xyz` |
| Configuration | `bazarr4k` Longhorn claim, 128Mi, mounted at `/config`: settings file, logs and the app's own backups |
| Database | `bazarr4k` on the shared [media-postgres](Application-media) cluster, role and Secret `media-postgres-bazarr4k` |
| Media | `media-vault-pvc` at `/vault`, read/write; NFS `10.10.10.104:/mnt/MasterPool/Vault` |
| File identity | UID/GID `1000`, pod `fsGroup: 1000` |

## How this deployment is arranged

The second Bazarr database allows UHD-specific movie matching and subtitle preferences without changing ordinary Bazarr. Select Radarr4k explicitly in the UI and verify the actual TV target if TV subtitles are also wanted. `/vault` is shared with the other applications; a separate instance does not create a separate filesystem.

## Library entries are missing

Start in Settings → Sonarr / Radarr and test the configured server. For the movie side of this instance, the intended target to check is `radarr4k` at `http://radarr4k.media.svc.cluster.local:7878`. Verify the selected target in the UI; the chart does not provision that connection. For TV, choose the intended `sonarr` or `sonarranime` endpoint on port 8989. Separate databases and API keys mean a successful connection to the wrong server can still show the wrong library.

If the upstream connection passes, synchronize the library in Bazarr and inspect its task/history result. Check whether the title has a language profile and whether the wanted language is already satisfied before treating the absence of a download as a failure.

## The title exists but subtitles are not written

```sh
kubectl -n media exec deploy/bazarr4k -- sh -c 'id; df -h /vault /config; ls -ld /vault /vault/Movies /vault/Shows'
kubectl -n media logs deploy/bazarr4k --tail=150
kubectl -n media get pvc bazarr4k media-vault-pvc
```

The media mount is intentionally writable and UID/GID is 1000. Compare the file path shown by Bazarr with the exact `/vault/...` path in Radarr/Sonarr. They share the same mount, so a path translation is normally unnecessary when those applications use `/vault`. Inspect the specific media directory with `ls -ld` and `test -w` if logs show permission failures; permissions at `/vault` alone do not prove sidecar creation will work deeper in the tree.

Provider errors require a different branch: inspect Settings → Providers and the provider’s test result. Authentication failures, rate limits, unavailable languages and no matching release each need different changes. A reachable Kubernetes Service cannot validate provider accounts or subtitle availability.

## UI unavailable or settings lost

```sh
kubectl -n media get pods -l app.kubernetes.io/instance=bazarr4k
kubectl -n media get svc bazarr4k
kubectl -n media get endpointslices -l kubernetes.io/service-name=bazarr4k
kubectl -n media describe pvc bazarr4k
```

Expect a ready endpoint on 6767 and the `bazarr4k` claim `Bound`. Missing endpoints lead to pod readiness/logs. A full 128Mi settings claim can stop logging and backups: check `df -h /config`, then inspect log growth before changing retention or storage. Preserve the original claim when recovering settings.

Sources: [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/bazarr4k.yaml), [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/bazarr4k/values.yaml). Related: [Media services](Media-services), [Live storage reference](Live-storage-reference), [Networking and access](Networking-and-access).
