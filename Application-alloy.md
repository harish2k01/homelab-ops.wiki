# 📥 Alloy log collection

Alloy is the log sender in namespace `monitoring`. Its DaemonSet discovers Kubernetes pods through the API, attaches namespace/app/container/pod labels, tails their logs using `loki.source.kubernetes`, and sends batches to **http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/push**. Grafana queries Loki separately.

The pipeline deliberately drops `kube-system` and `monitoring`. Missing logs from those namespaces are expected with this configuration. Debug logging is enabled, CPU is limited to **250m**, and Alloy clustering is disabled. Discovery currently has no node filter, so being a DaemonSet does not partition API log targets between replicas.

## When application logs disappear

```sh
kubectl -n monitoring get daemonset alloy
kubectl -n monitoring get pods -l app.kubernetes.io/name=alloy -o wide
kubectl -n monitoring logs daemonset/alloy -c alloy --tail=100
kubectl -n monitoring get configmap alloy -o yaml
kubectl get --raw /api/v1/namespaces/monitoring/services/loki:3100/proxy/ready
```

Look for discovery errors, forbidden pod/log requests, failed pushes, or Loki 429/5xx responses. Loki readiness should return `ready`. A healthy Loki with Alloy tail failures puts the problem before ingestion. If both work, verify Grafana's Loki data source and label/time-range selection; do not use Prometheus target health as proof of log collection.

## When an Alloy pod runs but never becomes ready

The live investigation found `alloy-sjkzn` on `apollo` timing out at `:12345/-/ready`, log-tail/API waits, and CPU throttling at the 250m limit. This is a known investigation lead, not a completed fix.

```sh
kubectl -n monitoring describe pod alloy-sjkzn
kubectl -n monitoring logs alloy-sjkzn -c alloy --tail=100
kubectl -n monitoring top pod --containers
kubectl -n monitoring get events --field-selector involvedObject.name=alloy-sjkzn
```

Compare replicas and investigate duplicate target collection, API client pressure, and CPU together. A larger readiness timeout would hide a symptom without restoring failed tails. Before changing partitioning, decide whether node-local discovery or clustered target ownership is intended; validate that each application is collected once afterward.

Sources: [Alloy configuration](https://github.com/harish2k01/homelab-ops/blob/main/charts/alloy/values.yaml). Related: [Loki](Application-loki), [Observability](Observability).
