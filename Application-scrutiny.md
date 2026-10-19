# 💽 Scrutiny disk history

Scrutiny's UI is **https://scrutiny.k8s.harish2k01.xyz**, namespace **`monitoring`**. This deployment is the web/history service. Physical Talos disk collection is a separate integration: installing the web chart alone does not discover every bare-metal drive.

## Where disk data comes from

HTTPRoute `scrutiny` → Service `scrutiny:8080` → Deployment `scrutiny`. The pod contains the web service and InfluxDB; web configuration points to `127.0.0.1:8086`. The local Scrutiny database path is `/opt/scrutiny/config/scrutiny.db`.

Longhorn claim `scrutiny-scrutiny` (1Gi) stores Scrutiny state; `scrutiny-influxdb` (2Gi) stores time-series history at `/var/lib/influxdb2`. Collector submissions populate the UI/history. Notification URLs are empty in these values, so Scrutiny's own notifications are not established. Prometheus/Alertmanager disk alerting follows the separate SMART monitoring path.

## UI works but disks or recent readings are missing

```sh
kubectl -n monitoring get deployment scrutiny
kubectl -n monitoring logs deployment/scrutiny --all-containers --tail=150
kubectl -n monitoring get pvc scrutiny-scrutiny scrutiny-influxdb
kubectl -n monitoring get pods -o wide
```

Check both containers' readiness and InfluxDB errors. Follow [Physical SSD monitoring](Physical-SSD-monitoring) to locate the collector/exporter and verify the intended physical disk mapping. A VM's virtual disk does not prove host SMART is available. Compare the UI's last sample time with collection logs: stale data is not evidence of current disk health.

## UI or history writes fail

```sh
kubectl -n monitoring describe deployment scrutiny
kubectl -n monitoring get events --sort-by=.lastTimestamp
kubectl -n monitoring port-forward service/scrutiny 8080:8080
```

Open `http://127.0.0.1:8080`. Direct access working points to route/networking. Mount failures point to Longhorn attachment; InfluxDB write/full-disk errors point to its own claim. To select an individual container log, get its name with `kubectl -n monitoring get deployment scrutiny -o jsonpath='{.spec.template.spec.containers[*].name}'`.

## Recovery

Preserve both Scrutiny database/config and InfluxDB history. Empty replacement InfluxDB storage may bring the UI back while losing trends, which is not a full recovery. Verify collector submissions after restoring. Disk-health monitoring does not back up the disks being monitored. [Live storage reference](Live-storage-reference) records both PVs and backup coverage.

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/scrutiny.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/scrutiny/values.yaml).
