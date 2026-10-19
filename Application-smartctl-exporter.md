# 🩺 Physical SSD monitoring

The local chart runs **monitoring/smartctl-exporter** as a privileged DaemonSet on nodes labelled **feature.node.kubernetes.io/cpu-model.hypervisor=none**. NFD supplies that classification. Virtual guests and unclassified nodes are excluded deliberately.

The pipeline discovers supported physical disks, exports SMART metrics and extended data, and exposes them through ServiceMonitor resources labelled **release: kube-prometheus-stack**. Prometheus feeds rules and Grafana's physical SSD dashboard. Collection/discovery run every **300 seconds**; scraping is **60 seconds** with a **30-second timeout**.

## When a physical disk or exporter is missing

```sh
kubectl get nodes -L feature.node.kubernetes.io/cpu-model.hypervisor
kubectl -n monitoring get daemonset smartctl-exporter
kubectl -n monitoring get pods -l app.kubernetes.io/instance=smartctl-exporter -o wide
kubectl -n monitoring get servicemonitor
kubectl -n monitoring logs daemonset/smartctl-exporter --all-containers=true --tail=100
```

First check whether the node is eligible, then whether device discovery supports the physical disk and its controller. A missing disk is unavailable telemetry, not a healthy disk with zero errors. No exporter on a VM is expected behavior.

## When exporters run but Grafana has no data

Check the Prometheus target, ServiceMonitor selector/port, scrape result, and dashboard query labels. The dashboard in the maintained [grafana-dashboards repository](https://github.com/harish2k01/grafana-dashboards) is a separate delivery path from this exporter chart.

Historical readiness timeouts appeared in the live event audit; compare current readiness and scrape freshness before calling an outage. A 300-second collection interval also means not every scrape contains a newly collected device sample.

If SMART reports degradation, identify the actual disk/node and protect its data before replacement. Do not use device erase, repair, or long self-test commands as routine dashboard troubleshooting. The [full SSD guide](Physical-SSD-monitoring) covers the metric/report integration and interpretation.

Sources: [local chart](https://github.com/harish2k01/homelab-ops/tree/main/charts/smartctl-exporter), [rules/manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/smartctl-exporter).
