# pve-exporter

Prometheus exporter for Proxmox, with credentials supplied through a referenced Secret.

**Use:** In use.  
**Namespace:** `monitoring`. **Argo CD project:** `default`.

Application definition: [argocd-apps/pve-exporter.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/pve-exporter.yaml).

## Scrape and credential path

The chart configures a Prometheus exporter for Proxmox. Its Proxmox target and
credential references are configured separately from its Kubernetes Service and
ServiceMonitor. Credentials and host-identifying addresses are omitted here.
Prometheus scrape success, successful Proxmox API authentication, and the presence
of the desired host/VM series are separate verification points.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=pve-exporter` | `0.1.0` | `pve-exporter` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `pve-exporter` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/pve-exporter` | `main` | `pve-exporter` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/pve-exporter/values.yaml

[charts/pve-exporter/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/pve-exporter/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `image.repository` | `prompve/prometheus-pve-exporter` |
| `image.tag` | `3.8.2` |
| `image.pullPolicy` | `IfNotPresent` |
| `proxmox.config.existingSecret` | `pve-exporter` |
| `service.type` | `ClusterIP` |
| `service.port` | `9221` |
| `service.targetPort` | `9221` |
| `serviceMonitor.enabled` | `True` |
| `serviceMonitor.interval` | `15s` |
| `serviceMonitor.labels.release` | `kube-prometheus-stack` |

</details>

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| SealedSecret | `pve-exporter` | Encrypted credential delivery; payload omitted. | [manifests/pve-exporter/pve-exporter-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/pve-exporter/pve-exporter-secret.yaml) |

## Operations

```sh
argocd app get pve-exporter
argocd app diff pve-exporter
kubectl -n monitoring get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
