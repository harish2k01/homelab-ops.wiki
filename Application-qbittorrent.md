# qbittorrent

Download client for media workflows with persistent configuration and shared download/media storage.

**Use:** In use.  
**Namespace:** `media`. **Argo CD project:** `default`.

Application definition: [argocd-apps/qbittorrent.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/qbittorrent.yaml).

## Place in the media workflow

This workload runs in the shared `media` namespace. Its image, HTTP exposure,
configuration persistence, and resource budget are recorded in the values below.
The shared storage layer is explained in [Media services](Media-services) and
[Storage and databases](Storage-and-databases).

Kubernetes supplies deployment and network endpoints. Indexer accounts, download
client connections, library paths, API keys, subtitle providers, and request-server
connections configured inside the application are a separate integration layer.
Installing the chart does not populate those UI-managed connections. The main,
4K, and anime instances remain separate Applications so their state and selected
libraries can differ.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=qbittorrent` | `0.1.2` | `qbittorrent` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `qbittorrent` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/qbittorrent/values.yaml

[charts/qbittorrent/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/qbittorrent/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `podSecurityContext.fsGroup` | `1000` |
| `env.PUID` | `1000` |
| `env.PGID` | `1000` |
| `env.TZ` | `Asia/Kolkata` |
| `env.WEBUI_PORT` | `8080` |
| `env.TORRENTING_PORT` | `6881` |
| `persistence.config.enabled` | `True` |
| `persistence.config.size` | `128Mi` |
| `persistence.config.storageClassName` | `longhorn` |
| `media.enabled` | `True` |
| `media.existingClaim` | `media-vault-pvc` |
| `media.mountPath` | `/vault` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `qbittorrent.k8s.harish2k01.xyz` |
| `resources.requests.cpu` | `100m` |
| `resources.requests.memory` | `512Mi` |
| `resources.limits.memory` | `1Gi` |

</details>

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get qbittorrent
argocd app diff qbittorrent
kubectl -n media get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
