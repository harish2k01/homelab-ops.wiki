# 🎚️ Profilarr

[Profilarr](https://github.com/Dictionarry-Hub/profilarr) manages quality profiles and custom formats for the *arr apps from one place, and pushes them into Radarr, Radarr 4K, Sonarr and Sonarr anime. Changing a profile here and syncing it replaces editing the same profile four times in four UIs.

It runs in `media` from the [harish2k01 profilarr chart](https://charts.harish2k01.in/), with a 512 MiB Longhorn claim for its database and synced profile repository, and is served at `https://profilarr.k8s.harish2k01.xyz`. It does not mount the media library.

The connection to each *arr instance (URL and API key) is set in Profilarr's own UI and stored on its claim, not in Helm values. Use the in-cluster Services: `http://radarr.media.svc.cluster.local:7878`, `radarr4k`, `sonarr` and `sonarranime` (port 8989).

## When a profile change does not reach an *arr app

```sh
kubectl -n media get pods -l app.kubernetes.io/name=profilarr
kubectl -n media logs deploy/profilarr --tail=100
```

Check the last sync result per instance in Profilarr's UI. An authentication error means the API key stored in Profilarr no longer matches that *arr instance (it changes if the *arr app is reset). A profile that syncs but is not used means the series or movie is still assigned another profile in the *arr app; Profilarr updates profiles, not assignments.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/profilarr/values.yaml), [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/profilarr.yaml), [Media services](Media-services).
