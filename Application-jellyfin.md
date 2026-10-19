# 🎞️ Jellyfin — libraries, playback and transcoding

Jellyfin is declared to read the media library and serve playback. The 19 October cluster inventory contained no Jellyfin Application, pod, Service or HTTPRoute. Use the first check below to establish whether it has since been installed; the mount and device settings here describe the repository deployment, not a claim that a server was reachable.

## Connection and storage reference

| Item | Address or setting |
| --- | --- |
| Namespace / workload | `media` / Deployment `jellyfin` |
| Internal endpoint | No live Service found in the 19 October inventory |
| Browser access | `https://jellyfin.k8s.harish2k01.xyz` |
| Configuration | `jellyfin` Longhorn claim, 32Gi, mounted at `/config` |

## How this deployment is arranged

The declared design separates a writable 32Gi Longhorn configuration volume from read-only NFS media. It exposes only selected library subPaths and passes through `/dev/dri` for optional hardware acceleration. Library definitions, playback policy and acceleration backend still belong in the Jellyfin UI. Since no live deployment was found, confirm the intended server before treating these choices as runtime configuration.

## Establish where the server is running

```sh
kubectl -n argocd get application jellyfin
kubectl -n media get deploy,pods,svc -l app.kubernetes.io/instance=jellyfin
kubectl -n media get httproute jellyfin
```

`NotFound` or no resources confirms that troubleshooting a Kubernetes endpoint is premature. Check whether the intended playback server is outside this deployment and use its configured URL. Do not create or synchronize the Application merely to investigate a request: deployment is a separate intentional change. If resources now exist, inspect their actual Service port with `kubectl -n media get svc jellyfin -o yaml` before testing it.

## A library is empty even though Radarr/Sonarr imported files

Jellyfin’s media mount differs from the automation apps: it uses selected subdirectories of `media-vault-pvc`, all **read-only**. Configure Jellyfin libraries using the container path in the left column, not the automation path in the middle.

| Jellyfin container path | Path seen by automation | NFS export subdirectory |
| --- | --- | --- |
| `/data/english` | `/vault/Movies/English Movies HD` | `Movies/English Movies HD` |
| `/data/english-uhd` | `/vault/Movies/English Movies UHD` | `Movies/English Movies UHD` |
| `/data/tamil` | `/vault/Movies/Tamil Movies HD` | `Movies/Tamil Movies HD` |
| `/data/tamil-uhd` | `/vault/Movies/Tamil Movies UHD` | `Movies/Tamil Movies UHD` |
| `/tv` | `/vault/Shows/Shows` | `Shows/Shows` |
| `/anime` | `/vault/Shows/Anime` | `Shows/Anime` |
| `/data/music` | `/vault/Music` | `Music` |

The backing export is `10.10.10.104:/mnt/MasterPool/Vault`. Once the deployment exists:

```sh
kubectl -n media exec deploy/jellyfin -- sh -c 'id; df -h /config /data/english; ls -ld /data/english /data/english-uhd /tv /anime /data/music'
kubectl -n media logs deploy/jellyfin --tail=150
```

Missing paths or failed subPath mounts point to the exact NFS directory name, including spaces/case. Visible files with an empty UI point to the configured library location, library scan or supported naming. Read-only media is intentional: operations that try to write metadata beside files need application settings compatible with that restriction; do not make the entire library writable just to clear an error.

## Playback starts but transcoding fails or uses CPU

The values request host `/dev/dri` and supplementary groups **44** and **105**, with UID/GID 1000. They do not prove a scheduled node has a supported GPU or that the media server enables the matching acceleration backend.

```sh
kubectl -n media get pods -l app.kubernetes.io/instance=jellyfin -o wide
kubectl -n media exec deploy/jellyfin -- sh -c 'id; ls -l /dev/dri; df -h /config'
kubectl -n media describe pod -l app.kubernetes.io/instance=jellyfin
```

Expect render/device nodes under `/dev/dri` and a container identity permitted to access them. Missing devices require checking the scheduled node and host-device mount. Present but inaccessible devices require checking actual node device group ownership against those supplementary groups. If access is correct, inspect Jellyfin’s hardware acceleration setting and the failed playback’s FFmpeg/transcode log; unsupported codecs, subtitles requiring burn-in and driver/backend mismatch are different causes. Direct-play success does not test hardware transcoding. A full 32Gi `/config` volume also requires attention before retrying repeated transcodes.

Sources: [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/jellyfin.yaml), [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/jellyfin/values.yaml). Related: [Media services](Media-services), [Live storage reference](Live-storage-reference), [Networking and access](Networking-and-access).
