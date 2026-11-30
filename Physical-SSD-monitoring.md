# 💽 Physical SSD monitoring

## Live coverage: 19 October 2026 (IST)

The `monitoring/smartctl-exporter` DaemonSet was **2/2 ready and available**. Its pods were Running with both `exporter` and `extended` containers ready and zero restarts: `smartctl-exporter-95p2w` on `hermes` and `smartctl-exporter-h8vg7` on `athena`. The live images were `quay.io/prometheuscommunity/smartctl-exporter:v0.14.0` and `python:3.13.7-alpine3.22`.

| Node / internal IP | Hardware label | Collection | Cached device report observed |
| --- | --- | --- | --- |
| `hermes` / `10.10.10.221` | `none` | Active | `/dev/sda`, SAMSUNG MZNLN128HAHQ-000H1, 128,035,676,160 bytes; SMART passed, 39 °C |
| `athena` / `10.10.10.223` | `none` | Active | `/dev/sda`, KINGSTON SA400S37240G, 240,057,409,536 bytes; SMART passed, 51 °C |
| `apollo` / `10.10.10.222` | `kvm` | Excluded by selector | Physical host storage must be observed outside this Kubernetes VM |
| `zeus` / `10.10.10.220` | `kvm` | Excluded by selector | Physical host storage must be observed outside this Kubernetes VM |

The two cached JSON reports were retrieved successfully through the Kubernetes API pod proxy, confirming that reports were actually served. Temperature and SMART status are point-in-time readings, not forecasts. Vendor-specific raw counters can be nonzero even when the device reports passed; use trends and vendor interpretation rather than treating every raw counter as a standardized failure count.

All three Longhorn storage nodes use `/var/lib/longhorn` on XFS; application volumes use ext4. SMART observes physical devices visible to the bare-metal Talos nodes, while Longhorn observes volume and replica health. See [Live storage reference](Live-storage-reference) for capacities and claim placement.

This audit verified pod availability and report retrieval. It did not independently verify every Prometheus target, alert evaluation, or Grafana panel. Those are separate checks from successful report serving.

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

If a disk-health panel is empty, first determine whether the node should be covered. `hermes` and `athena` should carry the `none` hypervisor label and each have one ready exporter pod. `apollo` and `zeus` should be excluded because their KVM disks do not expose the physical host SSD's SMART data. Adding a hostname exception would not make a VM disk reveal its host device.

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

Use the actual discovered device name. Reports contain device identifiers and low-level diagnostics. Infrastructure identifiers are documented where useful for this homelab; credential values and Secret data are excluded. The report endpoint has no public HTTPRoute.

The same report can be checked through the authenticated Kubernetes API without opening a port-forward:

```sh
kubectl -n monitoring get pods -o wide | findstr smartctl-exporter
kubectl get --raw /api/v1/namespaces/monitoring/pods/smartctl-exporter-95p2w:9634/proxy/reports/sda.json
```

Use the current pod name; the example is the `hermes` pod at the snapshot. On a POSIX shell, substitute `grep smartctl-exporter` for `findstr`. Expect a JSON document containing `device`, `model_name`, `smart_status`, `temperature`, and the device's raw SMART details. A 404 means the pod or report filename is wrong, or that device has not been discovered; it does not mean the disk is healthy. Pod-proxy authorization errors concern the client identity rather than the exporter.

If the exporter container is unready, inspect its logs and pod events for eligible-device discovery and host mount/device errors. If only `extended` is unready, inspect that container's logs and cached-report production. A report that stops updating is stale telemetry even if the last JSON document reports passed. If reports are current but metrics or panels are empty, continue through ServiceMonitor selection, Prometheus targets, loaded rules, Grafana datasource, and panel query rather than changing disk discovery.

If no exporter is scheduled, inspect the NFD label first. If the pod is unready, inspect device discovery and eligible disk presence. If reports exist but Grafana is empty, check ServiceMonitor selection, Prometheus targets, rule loading, Git Sync, data sources, and current panel queries in that order. A successful chart render does not validate runtime SMART access or Grafana rendering.

The chart includes read-only parser/report tests:

```sh
python -B charts/smartctl-exporter/tests/test_extended.py
```

Sources: [NFD values](https://github.com/harish2k01/homelab-ops/blob/main/charts/node-feature-discovery/values.yaml), [exporter chart](https://github.com/harish2k01/homelab-ops/tree/main/charts/smartctl-exporter), [alert rules](https://github.com/harish2k01/homelab-ops/blob/main/charts/smartctl-exporter/files/prometheus-rule.yaml).
