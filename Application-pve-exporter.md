# 📈 Proxmox metrics exporter

`pve-exporter` runs in **`monitoring`**, querying the Proxmox API at **10.10.10.100** and exposing metrics through Service **`pve-exporter:9221`**. There is no user-facing dashboard or persistent exporter volume.

## Scrape path and authentication

Prometheus → ServiceMonitor-generated exporter `/pve` request with target → Proxmox API. The ServiceMonitor supplies the configured target, runs every 15 seconds, and carries `release: kube-prometheus-stack`. Configuration comes from Secret `pve-exporter`, key `pve.yaml`; token permissions belong to the Proxmox account and that Secret.

A running exporter proves its process is up, while target reachability/authentication determines whether useful Proxmox metrics are returned. Historical metrics live in Prometheus, not this exporter.

## Proxmox dashboard has no data

```sh
kubectl -n monitoring get deployment pve-exporter
kubectl -n monitoring logs deployment/pve-exporter --tail=100
kubectl -n monitoring get servicemonitor | grep pve
kubectl -n monitoring get endpointslice -l kubernetes.io/service-name=pve-exporter
kubectl -n monitoring port-forward service/pve-exporter 9221:9221
```

Open `http://127.0.0.1:9221/pve?target=10.10.10.100`. This requests an actual Proxmox scrape; `/metrics` alone may show only process/exporter metrics. Timeouts suggest API reachability, while authentication/permission errors suggest the account/configuration. Repair that path before editing dashboard panels.

If direct metrics work, inspect Prometheus's scrape error and ServiceMonitor selectors. A missing target is discovery configuration; a discovered target with failures is a scrape problem. Check `up` and a known `pve_` series to distinguish these cases. A zero/absent metric is not automatically a powered-off host.

## Recovery

Redeploy the exporter from Git and restore the referenced Secret if required. No exporter data volume needs restoration. Avoid resetting the Proxmox host or rotating its token solely because a dashboard is empty. [Observability](Observability) explains the scrape path, and [Prometheus](Application-kube-prometheus-stack) owns historical metrics storage.

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/pve-exporter.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/pve-exporter/values.yaml).
- [Supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/pve-exporter).
