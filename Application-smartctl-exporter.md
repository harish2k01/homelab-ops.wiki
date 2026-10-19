# smartctl-exporter

Local physical-disk discovery/exporter chart with a read-only report sidecar, ServiceMonitor, and alerting resources.

**Use:** In use.  
**Namespace:** `monitoring`. **Argo CD project:** `default`.

Application definition: [argocd-apps/smartctl-exporter.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/smartctl-exporter.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://github.com/harish2k01/homelab-ops | `path=charts/smartctl-exporter` | `main` | `smartctl-exporter` |
| 2 | https://github.com/harish2k01/homelab-ops | `path=manifests/smartctl-exporter` | `main` | `smartctl-exporter` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`, `ServerSideApply=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/smartctl-exporter/values.yaml

[charts/smartctl-exporter/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/smartctl-exporter/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `image.repository` | `quay.io/prometheuscommunity/smartctl-exporter` |
| `image.tag` | `v0.14.0` |
| `image.pullPolicy` | `IfNotPresent` |
| `nodeSelector.feature.node.kubernetes.io/cpu-model.hypervisor` | `none` |
| `extended.image.repository` | `python` |
| `extended.image.tag` | `3.13.7-alpine3.22` |
| `extended.resources.requests.cpu` | `5m` |
| `extended.resources.requests.memory` | `32Mi` |
| `extended.resources.limits.memory` | `128Mi` |
| `serviceMonitor.interval` | `60s` |
| `serviceMonitor.scrapeTimeout` | `30s` |
| `serviceMonitor.labels.release` | `kube-prometheus-stack` |
| `resources.requests.cpu` | `10m` |
| `resources.requests.memory` | `32Mi` |
| `resources.limits.memory` | `128Mi` |

</details>

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| PrometheusRule | `smartctl-exporter` | Prometheus monitoring integration; target selectors/rules are in the linked source. | [manifests/smartctl-exporter/prometheus-rule.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/smartctl-exporter/prometheus-rule.yaml) |

## Operations

```sh
argocd app get smartctl-exporter
argocd app diff smartctl-exporter
kubectl -n monitoring get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
