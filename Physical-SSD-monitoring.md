# Physical SSD monitoring

## Hardware classification and scheduling

Node Feature Discovery examines CPU hardware every 60 seconds and publishes only the `feature.node.kubernetes.io/cpu-model.hypervisor` feature label. The local `smartctl-exporter` chart selects nodes with label value `none`, so newly classified bare-metal nodes automatically join collection without hard-coded hostnames. Nodes with a detected hypervisor, or without a classification label, are excluded. Tolerations allow collection on control-plane nodes as well as ordinary workers. A hypervisor that hides its identity can evade this classification.

The exporter observes physical ATA/NVMe devices visible to Kubernetes nodes. It cannot report the health of the host SSD behind a virtual disk presented to a VM; collect that on the Proxmox host instead. Scrutiny is also deployed, but this exporter/discovery/Grafana path is the explicit Prometheus integration for automatically selected bare-metal disks.

## Disk discovery and collection

The chart wraps upstream `smartctl-exporter:v0.14.0` because the upstream Helm chart does not expose the needed command and volume customization. Discovery scans host `/dev/disk/by-id`, excludes partitions, deduplicates aliases, and accepts ATA/NVMe identifiers. It rechecks every five minutes and restarts the exporter process when the set changes. Longhorn iSCSI volumes do not qualify. SAS/SCSI disks and USB bridges without supported identifiers are outside this discovery policy.

A node with no eligible disks remains unready, allowing pod availability alerts to identify missing collection. This is different from a successful scrape that reports a healthy physical disk. The discovery loop also caches full read-only `smartctl -x --json` reports every five minutes with a 30-second timeout per device. It does not initiate SMART self-tests.

A separate Python sidecar reads the cached reports without host device access. It exposes numeric fields as metrics, text descriptions, and per-device JSON reports through internal Service port 9634. Mutable raw strings stay in JSON rather than becoming ever-changing Prometheus labels; their numeric values are exported. Reports are ephemeral current snapshots, not a historical archive.

## Prometheus and dashboards

The ServiceMonitor scrapes every 60 seconds with a 30-second timeout and carries `release: kube-prometheus-stack`. The custom PrometheusRule uses the same release label. Alerts cover availability, failed reads, stale reports, endpoint failures, and hardware health conditions. The initial temperature threshold is 60 °C for 15 minutes and should be interpreted against a disk vendor's operating limits.

Grafana Git Sync reads `Infra/ssd-health.json` from the separate [grafana-dashboards repository](https://github.com/harish2k01/grafana-dashboards). The dashboard repeats essential health readings by node/disk pair. Vendor-specific SATA wear attributes are not universally comparable, and unsupported readings are omitted. Missing metrics represent unavailable telemetry.

## Read-only investigation

```sh
kubectl get nodes -L feature.node.kubernetes.io/cpu-model.hypervisor
kubectl -n monitoring get daemonset,pods,servicemonitor,prometheusrule
kubectl -n monitoring describe pod <smartctl-exporter-pod>
kubectl -n monitoring port-forward pod/<smartctl-exporter-pod> 9634:9634
```

With the port-forward running, inspect a discovered device's cached report:

```sh
curl http://127.0.0.1:9634/reports/sda.json
```

Use the actual discovered device name. Reports can contain disk serial numbers and other hardware identifiers; inspect them locally rather than copying complete responses into public issues. The report endpoint has no public HTTPRoute.

If no exporter is scheduled, inspect the NFD label first. If the pod is unready, inspect device discovery and eligible disk presence. If reports exist but Grafana is empty, check ServiceMonitor selection, Prometheus targets, rule loading, Git Sync, data sources, and current panel queries in that order. A successful chart render does not validate runtime SMART access or Grafana rendering.

The chart includes read-only parser/report tests:

```sh
python -B charts/smartctl-exporter/tests/test_extended.py
```

Sources: [NFD values](https://github.com/harish2k01/homelab-ops/blob/main/charts/node-feature-discovery/values.yaml), [exporter chart](https://github.com/harish2k01/homelab-ops/tree/main/charts/smartctl-exporter), [alert rules](https://github.com/harish2k01/homelab-ops/blob/main/manifests/smartctl-exporter/prometheus-rule.yaml).
