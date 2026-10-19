# 🚀 Speedtest Tracker

Speedtest Tracker is **https://speedtest.k8s.harish2k01.xyz** in **`monitoring`**. It measures connectivity from the pod's network path. Those results represent the homelab uplink/container path rather than a phone's Wi-Fi speed.

## Scheduling and stored results

HTTPRoute `speedtest-tracker` → Service `speedtest-tracker:80` → Deployment `speedtest-tracker`. All bundled external database options are disabled. `DB_CONNECTION=sqlite` stores history/config on Longhorn claim `speedtest-tracker` (1Gi), mounted at `/config`.

The application scheduler uses `SPEEDTEST_SCHEDULE="0 */3 * * *"`, with application/display timezone `Asia/Kolkata`. This is an in-container schedule, not a Kubernetes CronJob. No server/interface is pinned. Connectivity checks use `one.one.one.one` and external IP lookup `https://icanhazip.com`; the public dashboard is disabled.

## UI works but new results stop

```sh
kubectl -n monitoring get deployment speedtest-tracker
kubectl -n monitoring logs deployment/speedtest-tracker --tail=150
kubectl -n monitoring get pvc speedtest-tracker
kubectl -n monitoring get events --sort-by=.lastTimestamp
```

Compare against the last expected three-hour window rather than expecting minute-by-minute tests. Scheduler errors, Ookla server failures, DNS/egress failures, and SQLite write errors need different repairs. A successful manual UI test with no scheduled results points to scheduling; both failing points to the test/network path. A full `/config` can prevent result writes while the UI still displays history.

## Speed is unexpectedly low or inconsistent

Compare a test from the same LAN at a similar time. Concurrent downloads, backups, remote server load, and the selected pod node matter:

```sh
kubectl -n monitoring get pods -l app.kubernetes.io/instance=speedtest-tracker -o wide
```

Check the selected Ookla server and logs before pinning an interface/server. Keep before/after conditions comparable when assessing a network change. An ISP or remote test-server interruption is not automatically a Kubernetes failure.

## Site or storage fails

```sh
kubectl -n monitoring port-forward service/speedtest-tracker 8080:80
kubectl -n monitoring get httproute speedtest-tracker -o yaml
```

`http://127.0.0.1:8080` isolates the backend. If direct access works, route conditions should be accepted/resolved and diagnosis moves to Traefik/access/DNS. Mount failures require [Storage](Storage-and-databases) investigation before claim replacement.

## Recovery

Restore a consistent `/config` backup with its database and original application key/credential material. An empty new claim loses history. Replicas are not a retained backup; [Live storage reference](Live-storage-reference) records current storage and backup coverage.

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/speedtest-tracker.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/speedtest-tracker/values.yaml).
- [Supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/speedtest-tracker).
