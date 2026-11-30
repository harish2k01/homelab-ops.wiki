# 🔎 Prowlarr — indexers and application synchronization

Prowlarr centralizes indexer definitions and can synchronize them into the separate Radarr and Sonarr instances. Its databases (`prowlarr-main`, `prowlarr-log` on media-postgres) are independent of those applications; each application connection must target the correct instance and API key.

## Connection and storage reference

| Item | Address or setting |
| --- | --- |
| Namespace / workload | `media` / Deployment `prowlarr` |
| Internal endpoint | `http://prowlarr.media.svc.cluster.local:9696` |
| Browser access | `https://prowlarr.k8s.harish2k01.xyz` |
| Configuration | `prowlarr` Longhorn claim, 256Mi, mounted at `/config`: settings file, logs and the app's own backups |
| Database | `prowlarr-main` and `prowlarr-log` on the shared [media-postgres](Application-media) cluster, role and Secret `media-postgres-prowlarr` |

## How this deployment is arranged

Its 256Mi Longhorn claim stores indexers, credentials, tags and target-application connections. Add each Radarr/Sonarr instance independently, then use tags/sync options to control what is shared. The pod does not mount the media library because its role is search and indexer synchronization, not file import.

## No search results: locate the failing hop

1. Search for the same title interactively in Prowlarr. If it fails here, inspect the indexer’s test/history response before changing Radarr or Sonarr.
2. If Prowlarr finds releases but an automation application does not, check Settings → Apps for that instance, its sync settings and tags. Radarr uses port 7878; Sonarr uses 8989. `radarr4k` and `sonarranime` have their own endpoints and keys.
3. In the affected automation application, check its indexer entry and rejection reasons. Category/profile restrictions can reject otherwise valid search results.

```sh
kubectl -n media get svc prowlarr flaresolverr radarr radarr4k sonarr sonarranime
kubectl -n media get endpointslices -l kubernetes.io/service-name=prowlarr
kubectl -n media logs deploy/prowlarr --tail=150
```

Expect a Prowlarr endpoint on 9696. A failed HTTP request in logs is useful only with its destination and response: timeouts/DNS errors concern connectivity, 401/403 commonly concern credentials/access policy, and empty search results can be category/provider behavior. Do not publish URLs containing API keys.

## An indexer requires browser challenge handling

FlareSolverr is available at `http://flaresolverr.media.svc.cluster.local:8191`. Check the indexer-proxy configuration and tag matching in Prowlarr before assuming this helper is used. FlareSolverr is not a general CAPTCHA bypass and the deployment sets `CAPTCHA_SOLVER=none`. See [FlareSolverr](Application-flaresolverr) to test the helper independently. Tor is a separate SOCKS service at `tor-proxy.media.svc.cluster.local:9150`; neither helper is automatically applied to every indexer.

## UI or configuration database trouble

```sh
kubectl -n media get pvc prowlarr
kubectl -n media exec deploy/prowlarr -- sh -c 'df -h /config; ls -ld /config'
kubectl -n media describe pod -l app.kubernetes.io/instance=prowlarr
kubectl -n media port-forward svc/prowlarr 19696:9696
```

The claim should be `Bound` and `/config` writable with space remaining. Port-forward gives `http://localhost:19696` while the command is running. If it works and the browser hostname fails, follow the HTTPRoute/Traefik branch. Database errors or a new setup wizard require preserving the original configuration claim and investigating it before rebuilding indexer entries.

Sources: [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/prowlarr.yaml), [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/prowlarr/values.yaml). Related: [Media services](Media-services), [Live storage reference](Live-storage-reference), [Networking and access](Networking-and-access).
