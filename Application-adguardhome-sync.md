# 🔁 AdGuard Home Sync

[adguardhome-sync](https://github.com/bakito/adguardhome-sync) keeps the Raspberry Pi's AdGuard Home at **10.10.10.106** identical to the cluster's [AdGuard Home](Application-adguard-home). If the cluster's DNS at `.251` is down and clients fall back to the Pi, they keep the same filter lists, custom rules, DNS rewrites (the `*.k8s.harish2k01.xyz` names), clients and blocked services.

It runs in `adguard-home` from the [harish2k01 adguardhome-sync chart](https://charts.harish2k01.in/) with the upstream image `ghcr.io/bakito/adguardhome-sync`. It syncs every 10 minutes and once at start-up:

| Setting | Value |
|---|---|
| Origin | `http://adguard-home-web.adguard-home.svc.cluster.local` |
| Replica 1 | `http://10.10.10.106` (the Pi) |
| Not synced | TLS settings and DHCP (certificate paths differ, and only one DHCP server should run) |
| Logins | SealedSecret `adguardhome-sync-credentials`: `origin-username`, `origin-password`, `replica1-username`, `replica1-password` |
| Web UI | `https://adguard-sync.k8s.harish2k01.xyz`: last result, live log and a **Synchronize** button. No login of its own |
| Metrics | ServiceMonitor; `adguard_home_sync_sync_successful{hostname="10.10.10.106"}` is 1 after a good sync |

It keeps no state of its own: no volume, and deleting the pod loses nothing.

## When the Pi has stale settings

```sh
kubectl -n adguard-home get pods -l app.kubernetes.io/name=adguardhome-sync
kubectl -n adguard-home logs deploy/adguardhome-sync --tail=50 | grep -E 'Sync done|ERROR|WARN'
```

Each run ends with `Sync done` and a duration (about 15–25 s to the Pi). `ERROR` lines name the instance and API call that failed. A login error means the SealedSecret no longer matches that instance's password: reseal it (see [Secrets and identity](Secrets-and-identity#sealing-a-new-secret)). `Versions do not match` is a warning, not a failure, but keep the Pi on the same AdGuard Home version as the origin so newer settings sync cleanly.

## When the app shows Progressing or the UI does not load

The readiness check `/readyz` logs in to both instances on every probe, and the Pi 3 can take several seconds to answer. The probe allows 10 s every 30 s. If the Pi is down, the pod goes not-ready, Traefik has no backend and the UI does not load, even though the cluster's AdGuard is fine. Check the Pi first:

```sh
curl -s -o /dev/null -w '%{http_code} %{time_total}s\n' http://10.10.10.106/
```

The Uptime Kuma monitor **AdGuard Home Sync** checks the same `/readyz`, so it also goes red when the Pi is unreachable.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/adguardhome-sync/values.yaml), [chart](https://github.com/harish2k01/helm-charts/tree/main/charts/adguardhome-sync), [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/adguardhome-sync.yaml).
