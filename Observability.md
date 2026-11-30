# 📊 Metrics, logs, dashboards, and alerts

Metrics and logs use separate pipelines. Prometheus answers questions about
resource use and availability; Loki stores pod logs collected by Alloy and Talos
node logs forwarded by Vector.
Grafana queries both. Start with the pipeline for the missing signal, then follow
it from producer through discovery/ingestion to the dashboard or alert.

```mermaid
flowchart LR
    Exporters[Exporters and app metrics] --> Discovery[ServiceMonitor / PodMonitor / ScrapeConfig]
    Discovery --> Prom[Prometheus]
    Prom --> Grafana[Grafana dashboards]
    Prom --> Alerts[Alertmanager / notification integration]
    Pods[Pod log streams] --> Alloy[Alloy discovery and log collection]
    Alloy --> Loki[Loki]
    Talos[Talos services and kernel] --> Vector[Vector DaemonSet]
    Vector --> Loki
    Loki --> Grafana
```

The [dated monitoring checks](Live-cluster-status) record current inventory and
known issues. The procedures here explain how to verify the pipeline yourself.

## Metrics, rules, and notifications

The `kube-prometheus-stack` Application in `monitoring` supplies Prometheus Operator, Prometheus, Alertmanager, Grafana, and Kubernetes monitoring components. Prometheus retains 30 days of metrics on a 25 GiB Longhorn claim and discovers targets through EndpointSlices. `kubectl top` and resource-based autoscaling use [metrics-server](Application-metrics-server), not Prometheus. Grafana persists its application state on a 2 GiB Longhorn claim. Alertmanager uses Longhorn as well and a 120-hour retention setting. Retention duration does not guarantee capacity: ingestion rate and series cardinality still determine disk use.

Prometheus Operator turns ServiceMonitor, PodMonitor, ScrapeConfig, and PrometheusRule resources into working scrape and rule configuration. The values keep `*SelectorNilUsesHelmValues: true`; empty selector objects in the values therefore do not mean unrestricted discovery. The rendered Helm release selectors matter. Custom resources in this repository commonly carry `release: kube-prometheus-stack`, including Longhorn and physical SSD monitoring.

A ServiceMonitor first has to match Prometheus' resource and namespace selectors, then select a Service whose named port resolves to a reachable endpoint. A healthy exporter pod can remain absent from Prometheus if any link fails. ScrapeConfig resources cover endpoints that do not fit ordinary application Service discovery; examples include Raspberry Pi and Uptime Kuma monitoring. Credentials for authenticated scrape endpoints remain in Secret references.

Alertmanager routes alerts to its configured receiver integration, including the Discord-backed configuration. Robusta provides additional operational alert handling and context. Their receiver credentials and destination identifiers are not reproduced in this wiki. A firing rule, delivered notification, and working dashboard are separate checks.

## Logs

Alloy discovers Kubernetes pods, maps namespace, app, container, and pod metadata into labels, and reads logs through the Kubernetes API. Its configured processing pipeline forwards to `http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/push`. Loki uses monolithic mode with one single-binary replica, replication factor one, filesystem object storage, a 10 GiB Longhorn claim and **30-day retention** (compactor deletes older chunks). The schema uses TSDB/v13. Loki's built-in authentication is disabled in these values, so reachability and surrounding access controls matter.

Talos's own logs (machined, kubelet, etcd, containerd and the kernel) never pass through pods. Each node's Talos config sends service logs to `tcp://127.0.0.1:6050` and kernel messages to `127.0.0.1:6051`, where the Vector DaemonSet (host network, runs on every node including the control plane) listens and pushes them to Loki with labels `job`, `node` and `service`. Query them in Grafana with `{job="talos", node="zeus", service="etcd"}`. Missing node logs point to the Talos logging destination or the Vector pod on that node, not Alloy.

Alloy discovery and Loki ingestion are distinct from Prometheus metrics collection. A working metrics target does not prove logs exist; a running Alloy pod does not prove Loki accepted a batch. Check both the sender's and receiver's logs when ingestion stalls.

## Dashboards and Grafana state

There are two dashboard delivery paths:

1. kube-prometheus-stack provisions its 26 built-in dashboards as ConfigMaps labelled `grafana_dashboard: "1"`, which Grafana's sidecar loads from all namespaces. The local `grafana-dashboards` chart in this repository is **not deployed**: its Application file was removed on 1 December 2026 and the chart is kept for reference.
2. Grafana Git Sync uses the separate [grafana-dashboards repository](https://github.com/harish2k01/grafana-dashboards), including `Infra/ssd-health.json`, for the maintained homelab dashboards. Its connection and application UI state are not fully declared by the Helm values here.

The stack provisions Prometheus and Alertmanager data sources. `grafana.additionalDataSources` is empty in this values file; that is not evidence that no other data sources exist in the Grafana UI. Provisioned dashboard UI updates are disabled for the sidecar provider, so edit the appropriate source repository rather than relying on a UI save to change its declared definition.

## Coverage and interpretation

The inventory includes Proxmox, qBittorrent, Uptime Kuma, application and infrastructure metrics, and the dedicated physical SSD pipeline. Exporters often depend on credentials or external host availability. Missing or stale metrics mean unavailable telemetry; they should not be represented as healthy zero values. SMART monitoring applies only to supported physical disks on classified bare-metal nodes; see [Physical SSD monitoring](Physical-SSD-monitoring).

```sh
kubectl -n monitoring get prometheus,alertmanager,pods,pvc
kubectl get servicemonitor,podmonitor,scrapeconfig,prometheusrule -A
kubectl -n monitoring get service,endpointslice
kubectl -n monitoring get prometheus -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{.spec.serviceMonitorSelector}{"\n"}{.spec.scrapeConfigSelector}{"\n"}{end}'
```

Use the Prometheus Targets and Rules pages to validate loaded configuration, current scrape errors, and rule evaluation. Verify Grafana panel queries against current series and data sources after importing or syncing a dashboard. JSON validation and an Argo CD Synced state do not establish successful panel rendering.

Sources: [stack values](https://github.com/harish2k01/homelab-ops/blob/main/charts/kube-prometheus-stack/values.yaml), [monitoring resources](https://github.com/harish2k01/homelab-ops/tree/main/charts/kube-prometheus-stack), [Alloy values](https://github.com/harish2k01/homelab-ops/blob/main/charts/alloy/values.yaml), [Loki values](https://github.com/harish2k01/homelab-ops/blob/main/charts/loki/values.yaml), [Vector values](https://github.com/harish2k01/homelab-ops/blob/main/charts/vector/values.yaml), [Uptime Kuma scrape configuration](https://github.com/harish2k01/homelab-ops/tree/main/charts/uptime-kuma).

## Known incident: Alloy readiness and missing log streams

`monitoring/alloy-sjkzn` on node `apollo` was running but unready. Its readiness
request to `http://10.244.0.157:12345/-/ready` repeatedly timed out. The event
series began **18 October at 01:52 IST** and had reached **15,056 occurrences**
by 19 October at 17:11 IST. This is a persistent issue, not a newly starting pod
being mistaken for an outage.

The narrow log sample showed Kubernetes log-tail requests timing out and
client-side API throttling waits, including waits over a minute. Its CPU limit
is `250m`; a metrics snapshot observed that container at `250m`, while the other
two Alloy containers were around `14–19m`. Prometheus independently reported CPU
throttling. These are useful pressure signals; they do not establish a single
root cause.

The live `alloy` ConfigMap uses cluster-wide pod discovery and
`loki.source.kubernetes`, with neither a node-name filter nor pipeline clustering
to partition targets across the three DaemonSet replicas. It excludes
`kube-system` and `monitoring`, and enables debug logging. Review target
partitioning, duplicate log collection, API client load, and CPU limits together
before selecting a change. Increasing the readiness timeout alone would leave
the log-tail failures unexplained.

```sh
kubectl -n monitoring get daemonset alloy
kubectl -n monitoring get pod alloy-sjkzn -o wide
kubectl -n monitoring get events --field-selector involvedObject.name=alloy-sjkzn
kubectl -n monitoring logs alloy-sjkzn -c alloy --tail=50
kubectl -n monitoring top pod --containers
```

The SMART exporter also had intermittent historical readiness timeouts in its
event history, but both exporter pods were ready at the audit. That history is
not evidence of a current exporter outage. See [Live cluster status](Live-cluster-status),
[Live network reference](Live-network-reference), and
[Live storage reference](Live-storage-reference) for the related snapshot.
