# 🪵 Loki log storage

Loki receives Alloy's batches at **http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/push** and serves log queries to Grafana. It runs as the single-binary StatefulSet **monitoring/loki**, pod **loki-0**.

The deployment uses **filesystem storage**, **TSDB/v13**, **replication factor 1**, and a **5 GiB Longhorn** claim. Loki authentication is disabled in these values. There is one application-level copy; Longhorn's replicas do not make Loki distributed or provide a historical log backup.

## When logs stop appearing

```sh
kubectl -n monitoring get statefulset loki
kubectl -n monitoring get pod loki-0
kubectl -n monitoring get service loki
kubectl -n monitoring get pvc
kubectl -n monitoring logs loki-0 --tail=100
kubectl get --raw /api/v1/namespaces/monitoring/services/loki:3100/proxy/ready
```

The readiness endpoint should return `ready`. Check disk-full, read-only filesystem, schema/config, and ingestion rejection messages. Alloy push errors identify failed ingestion even if old logs remain queryable. If Loki is healthy, check [Alloy](Application-alloy): the current pipeline excludes `monitoring` and `kube-system`.

## When Grafana queries fail but ingestion works

Verify Grafana's Loki data-source URL and test the data-source connection. The supplied stack values do not declare an additional Loki data source, so UI-managed configuration must be considered. Narrow the query/time range and inspect Loki query errors rather than assuming the entire pipeline is down.

If a volume fills, inspect consumption and retention configuration before expanding or deleting anything. Preserve a usable snapshot/backup before changing storage or schema. Do not remove Loki's claim to make a pod start: it contains the stored logs, and a fresh ready pod would hide their loss.

Sources: [Loki values](https://github.com/harish2k01/homelab-ops/blob/main/charts/loki/values.yaml), [log architecture](Observability), [storage reference](Live-storage-reference).
