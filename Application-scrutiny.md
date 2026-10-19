# scrutiny

Disk-health UI and telemetry services configured separately from the physical Talos disk exporter.

**Use:** In use.  
**Namespace:** `monitoring`. **Argo CD project:** `default`.

Application definition: [argocd-apps/scrutiny.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/scrutiny.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=scrutiny` | `0.2.2` | `scrutiny` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `scrutiny` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/scrutiny/values.yaml

[charts/scrutiny/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/scrutiny/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `image.repository` | `ghcr.io/analogj/scrutiny` |
| `image.tag` | `v0.9.2-web` |
| `image.pullPolicy` | `IfNotPresent` |
| `influxdb.image.repository` | `influxdb` |
| `influxdb.image.tag` | `2.8` |
| `influxdb.image.pullPolicy` | `IfNotPresent` |
| `service.port` | `8080` |
| `scrutiny.web.influxdb.host` | `127.0.0.1` |
| `scrutiny.web.influxdb.port` | `8086` |
| `persistence.enabled` | `True` |
| `persistence.accessMode` | `ReadWriteOnce` |
| `persistence.storageClassName` | `longhorn` |
| `persistence.scrutiny.size` | `1Gi` |
| `persistence.influxdb.size` | `2Gi` |
| `ingress.enabled` | `False` |
| `ingress.className` | `traefik` |
| `ingress.host` | `scrutiny.local` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `scrutiny.k8s.harish2k01.xyz` |
| `probes.enabled` | `True` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `ingress.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `influxdb.resources`
- `ingress.annotations`
- `resources`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get scrutiny
argocd app diff scrutiny
kubectl -n monitoring get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
