# 📊 Dashboard provisioning

This local chart turns JSON files under **charts/grafana-dashboards/dashboards/&lt;folder&gt;/** into ConfigMaps. It labels them **grafana_dashboard: "1"** and annotates **grafana_folder**. The Grafana sidecar in `monitoring/kube-prometheus-stack-grafana` watches those labels across namespaces and provisions the files into Grafana.

There is also a separate maintained **grafana-dashboards** Git repository connected through Grafana Git Sync. These are two delivery paths. Editing one does not update a dashboard owned by the other.

The dedicated `grafana-dashboards` Argo Application was absent from the live inventory, although its declaration is maintained in this repository. Do not assume it is syncing merely because Grafana itself is healthy, or activate it blindly during an incident.

## When a dashboard is missing or an edit never appears

```sh
kubectl -n argocd get application grafana-dashboards
kubectl get configmap -A -l grafana_dashboard=1
kubectl -n monitoring get pod -l app.kubernetes.io/name=grafana
kubectl -n monitoring get deployment kube-prometheus-stack-grafana -o jsonpath='{.spec.template.spec.containers[*].name}'
```

First identify whether the dashboard belongs to a chart ConfigMap or Grafana Git Sync. For ConfigMaps, verify the expected JSON key, sidecar label, and folder annotation. Read the dashboard sidecar's logs using its container name from the last command. For Git Sync, inspect that connection's status and expected branch/path in Grafana.

## When the dashboard loads but panels are empty

Check the panel's data source, time range, metric labels, and query against Prometheus. A successfully provisioned JSON file does not prove its metrics exist. For SSD dashboards, also check [SMART collection](Application-smartctl-exporter).

The sidecar provider disables UI updates; fix a chart-owned dashboard in Git. Export any intentional UI edits before resolving provisioning conflicts. Grafana's Longhorn volume stores UI state, while Git remains the source for provisioned dashboard definitions.

Sources: [chart](https://github.com/harish2k01/homelab-ops/tree/main/charts/grafana-dashboards), [maintained dashboards](https://github.com/harish2k01/grafana-dashboards), [Observability](Observability).
