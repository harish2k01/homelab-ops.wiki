# qbittorrent-exporter

Prometheus exporter for the qBittorrent API, connected through configured application and monitoring endpoints.

**Use:** In use.  
**Namespace:** `monitoring`. **Argo CD project:** `default`.

Application definition: [argocd-apps/qbittorrent-exporter.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/qbittorrent-exporter.yaml).

## Application API and Prometheus

The exporter reaches qBittorrent through its configured API endpoint and exposes
a separate metrics Service. The ServiceMonitor connects that Service to Prometheus.
Exporter pod readiness alone cannot establish qBittorrent API authentication;
scrape results and application-specific metrics identify that second dependency.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=qbittorrent-exporter` | `0.1.0` | `qbittorrent-exporter` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `qbittorrent-exporter` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/qbittorrent-exporter` | `main` | `qbittorrent-exporter` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/qbittorrent-exporter/values.yaml

[charts/qbittorrent-exporter/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/qbittorrent-exporter/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `ghcr.io/martabal/qbittorrent-exporter` |
| `image.tag` | `v2.0.1` |
| `image.pullPolicy` | `IfNotPresent` |
| `qbittorrent.auth.existingSecret` | `qbittorrent-exporter-auth-secret` |
| `service.type` | `ClusterIP` |
| `service.port` | `8090` |
| `service.targetPort` | `8090` |
| `serviceMonitor.enabled` | `True` |
| `serviceMonitor.interval` | `30s` |
| `serviceMonitor.path` | `/metrics` |
| `serviceMonitor.labels.release` | `kube-prometheus-stack` |

</details>

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

<details><summary>Relevant fields with no repository override</summary>

- `affinity`
- `nodeSelector`
- `resources`
- `tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| SealedSecret | `qbittorrent-exporter-auth-secret` | Encrypted credential delivery; payload omitted. | [manifests/qbittorrent-exporter/qbittorrent-exporter-auth-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/qbittorrent-exporter/qbittorrent-exporter-auth-secret.yaml) |

## Operations

```sh
argocd app get qbittorrent-exporter
argocd app diff qbittorrent-exporter
kubectl -n monitoring get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
