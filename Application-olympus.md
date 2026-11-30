# 📱 Olympus backend

[Olympus](https://github.com/harish2k01/olympus) is an always-on Android display for this homelab: a phone beside the server shows a clock, one verdict (All clear, N need you, or Unknown) and the incidents that need attention. The `olympus-backend` Go service in the cluster feeds it; the Android app itself is installed separately.

The Application deploys `deploy/` from the `olympus` repository, not from this one, into namespace `olympus`:

| Resource | Purpose |
|---|---|
| `olympus-backend` Deployment | Collects state and streams it to paired phones over one authenticated Server-Sent Events connection; port 8080 |
| `olympus-history` PVC | 1 GiB Longhorn volume for webhook and incident history (up to 2,000 records and 30 days, active incidents kept) |
| HTTPRoute | `https://olympus.k8s.harish2k01.xyz` |
| ClusterRole `olympus-readonly` | Read access to nodes, workloads, events and Argo CD Applications for the glance and resource maps. Secrets appear only as metadata; their contents are never read |
| ClusterRole `olympus-actions` | With `ACTIONS_ENABLED=true` (set), the backend may patch Deployments, StatefulSets and DaemonSets (restarts), delete Pods, and patch Argo CD Applications (for example a sync or refresh) on request from a paired phone |

The backend samples Prometheus every 15 seconds, watches Kubernetes, reads Argo CD application health and Uptime Kuma checks, and accepts authenticated webhooks. Uptime Kuma, Robusta and the *arr apps must be pointed at its webhook endpoint by hand; deploying it does not connect them.

## When the phone shows Unknown or stale data

```sh
kubectl -n olympus get pods,pvc,httproute
kubectl -n olympus logs deploy/olympus-backend --tail=100
```

Unknown means the backend could not confirm a source, not that everything is fine. Collector errors in the log name the failing source (Prometheus, Argo CD, Kubernetes, Uptime Kuma). If the backend is healthy but the phone is stale, check the phone's connection to the route and its pairing in the app's Settings. Image updates arrive through the `olympus` repository's `deploy/` folder; Argo CD syncs them from `main`.

Sources: [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/olympus.yaml), [olympus repository](https://github.com/harish2k01/olympus).
