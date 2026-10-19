# 🟢 Uptime Kuma monitoring

Uptime Kuma runs at **https://uptimekuma.k8s.harish2k01.xyz** in **`monitoring`**. It executes monitors and notifications configured in its UI. A ready Kubernetes pod does not establish that every target is healthy or even configured.

## Components and saved state

HTTPRoute `uptime-kuma` → Service `uptime-kuma:3001` → Deployment `uptime-kuma` → MariaDB Service `uptime-kuma-db:3306`. Internal MariaDB is enabled for database `uptime_kuma`, referencing `uptime-kuma-secret` for credentials.

Longhorn claim `uptime-kuma` (2Gi) retains application files/configuration at `/app/data`; `data-uptime-kuma-db-0` (2Gi) retains MariaDB at `/var/lib/mysql`. Monitor definitions, history, notification channels, and status-page setup are application state. Preserve that state alongside the database when planning recovery.

## All monitors suddenly report down

Compare the targets' paths first. Shared DNS, routing, tunnel, or credential failures can affect many targets simultaneously. Kuma measures from inside the cluster, which can differ from a LAN browser or an internet client.

```sh
kubectl -n monitoring logs deployment/uptime-kuma --tail=150
kubectl -n monitoring get pods -l app.kubernetes.io/instance=uptime-kuma -o wide
kubectl -n monitoring get events --sort-by=.lastTimestamp
```

Use each monitor's exact error: DNS failure, timeout, TLS expiry, HTTP rejection, and assertion mismatch require different repairs. [Networking](Networking-and-access) explains internal/external hostname paths. Kuma's reachable UI is not evidence that its monitored destinations work.

## UI fails or history/settings disappear

```sh
kubectl -n monitoring get deployment uptime-kuma
kubectl -n monitoring get statefulset uptime-kuma-db
kubectl -n monitoring logs statefulset/uptime-kuma-db --tail=100
kubectl -n monitoring get pvc uptime-kuma data-uptime-kuma-db-0
kubectl -n monitoring port-forward service/uptime-kuma 3001:3001
```

Open `http://127.0.0.1:3001`. Direct access working points to HTTPRoute/access/DNS. Database errors or an unexpectedly empty UI call for confirming the intended database/claim before creating new monitors. A fresh empty instance can conceal missing data or a wrong connection.

## Alerts do not arrive

Run the notification integration's test action in Kuma and inspect its result/logs at the same time. Review retry thresholds, notification assignment, destination credentials, and provider errors. These are UI settings. Prometheus ServiceMonitor or Alertmanager edits do not repair Kuma's separate notification channels.

## Recovery

Recover MariaDB and application data with original required Secrets. Verify a known monitor, historical records, and a test notification before trusting the restore. A system that monitors backup endpoints is not itself a backup of its configuration. [Live storage reference](Live-storage-reference) identifies both claims and backup coverage.

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/uptime-kuma.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/uptime-kuma/values.yaml).
- [Supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/uptime-kuma).
