# 📈 Prometheus, Alertmanager, and Grafana

The stack in **monitoring** supplies Prometheus Operator, Prometheus, Alertmanager, Grafana, kube-state-metrics, and node-exporter. Exporter endpoints → ServiceMonitor/PodMonitor/ScrapeConfig discovery → Prometheus samples/rules → Alertmanager routing is the alert path. Grafana queries data sources separately.

Internal UIs use **prometheus.k8s.harish2k01.xyz**, **alertmanager.k8s.harish2k01.xyz**, and **grafana.k8s.harish2k01.xyz**, all through Traefik at **10.10.10.252**. Prometheus retains **30 days** on a **20 GiB Longhorn** claim; Grafana has **2 GiB** persistent UI state. Retention duration still depends on disk capacity and ingestion.

```mermaid
flowchart LR
  Exporters[Application and node exporters] --> Monitors[Monitor selectors and endpoints]
  Monitors --> Prometheus[Prometheus samples and rules]
  Prometheus --> Grafana[Grafana panels]
  Prometheus --> Alertmanager[Alertmanager grouping and routing]
  Alertmanager --> Discord[Configured notification receiver]
```

## When a metric or dashboard has no data

```sh
kubectl -n monitoring get prometheus,alertmanager,pods,pvc
kubectl -n monitoring get servicemonitor,podmonitor,scrapeconfig
kubectl get --raw /api/v1/namespaces/monitoring/services/prometheus-operated:9090/proxy/api/v1/targets
```

Check whether the target is absent, down, or up with the expected metric. An absent target suggests monitor selectors/namespaces; a down target suggests endpoint/port/auth/connectivity. Custom monitors commonly need **release: kube-prometheus-stack**. A target being up does not validate a dashboard's query labels or time range.

## When an alert fires but no message arrives

```sh
kubectl -n monitoring get prometheusrule
kubectl -n monitoring logs statefulset/alertmanager-kube-prometheus-stack-alertmanager --tail=100
kubectl -n monitoring logs deployment/kube-prometheus-stack-operator --tail=100
```

Verify the rule is loaded/firing, Alertmanager receives it, and grouping/inhibition/silences/receiver routing permit delivery. The Discord integration has credential-backed configuration; inspect errors without publishing webhook URLs. Robusta is a separate notification/enrichment path.

For unavailable UIs, check their HTTPRoutes/Service endpoints before changing Prometheus. For Pending/readonly claims inspect [Longhorn](Application-longhorn). Preserve Grafana UI configuration and real backups before storage changes; reinstalling the chart does not recreate every UI-created data source or Git Sync connection.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/kube-prometheus-stack/values.yaml), [monitoring manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/kube-prometheus-stack), [Observability](Observability).
