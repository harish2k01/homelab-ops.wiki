# 📈 qBittorrent metrics exporter

`qbittorrent-exporter` runs in **`monitoring`**, querying **`http://qbittorrent.media.svc.cluster.local:8080`**. Prometheus scrapes Service **`qbittorrent-exporter:8090/metrics`** every 30 seconds. Torrent state remains with qBittorrent in `media`; this exporter has no PVC.

## Authentication and discovery

The selected authentication mode is **`apiKey`**, using Secret `qbittorrent-exporter-auth-secret`, key `api-key`. Values explicitly choose this for qBittorrent 5.2.0+; older username/password assumptions can fail after an upgrade. The enabled ServiceMonitor carries `release: kube-prometheus-stack`.

## Metrics disappear or the dashboard is empty

```sh
kubectl -n monitoring get deployment qbittorrent-exporter
kubectl -n monitoring logs deployment/qbittorrent-exporter --tail=120
kubectl -n monitoring get secret qbittorrent-exporter-auth-secret
kubectl -n media get service qbittorrent
kubectl -n media get endpointslice -l kubernetes.io/service-name=qbittorrent
kubectl -n monitoring get servicemonitor | grep qbittorrent
```

HTTP 401/403 from qBittorrent points to API key/mode compatibility; timeout/refused connections point to backend Service/readiness. Check qBittorrent's Web UI/API settings and the Secret delivery without exposing the API key. A healthy exporter pod does not prove its upstream API request succeeded.

```sh
kubectl -n monitoring port-forward service/qbittorrent-exporter 8090:8090
```

Open `http://127.0.0.1:8090/metrics` and compare with Prometheus's target error. qBittorrent-specific series present directly but missing in Prometheus point to selection/scraping. Only process metrics call for returning to exporter logs/backend authentication.

## Recovery and data ownership

Correct the upstream URL/auth configuration in Git or repair Secret delivery, then verify a successful scrape and known torrent metric. No exporter claim needs restoration. Deleting qBittorrent configuration/download storage would not fix a metrics-only failure. See [qBittorrent](Application-qbittorrent), [Media services](Media-services), and [Observability](Observability).

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/qbittorrent-exporter.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/qbittorrent-exporter/values.yaml).
- [Supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/qbittorrent-exporter).
