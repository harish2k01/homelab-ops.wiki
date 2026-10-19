# jellyfin

Media playback server consuming the shared media storage made available to media workloads.

**Use:** In use.  
**Namespace:** `media`. **Argo CD project:** `default`.

Application definition: [argocd-apps/jellyfin.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/jellyfin.yaml).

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
| 1 | https://harish2k01.github.io/helm-charts | `chart=jellyfin` | `0.1.2` | `jellyfin` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `jellyfin` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/jellyfin/values.yaml

[charts/jellyfin/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/jellyfin/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `podSecurityContext.fsGroup` | `1000` |
| `podSecurityContext.supplementalGroups[0]` | `44` |
| `podSecurityContext.supplementalGroups[1]` | `105` |
| `env.PUID` | `1000` |
| `env.PGID` | `1000` |
| `env.TZ` | `Asia/Kolkata` |
| `persistence.config.enabled` | `True` |
| `persistence.config.size` | `32Gi` |
| `persistence.config.storageClassName` | `longhorn` |
| `media.enabled` | `True` |
| `media.existingClaim` | `media-vault-pvc` |
| `media.mounts[0].mountPath` | `/data/english` |
| `media.mounts[1].mountPath` | `/data/english-uhd` |
| `media.mounts[2].mountPath` | `/data/tamil-uhd` |
| `media.mounts[3].mountPath` | `/data/tamil` |
| `media.mounts[4].mountPath` | `/tv` |
| `media.mounts[5].mountPath` | `/anime` |
| `media.mounts[6].mountPath` | `/data/music` |
| `hostDevices.enabled` | `True` |
| `hostDevices.devices[0].mountPath` | `/dev/dri` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `jellyfin.k8s.harish2k01.xyz` |

</details>

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

<details><summary>Relevant fields with no repository override</summary>

- `resources`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get jellyfin
argocd app diff jellyfin
kubectl -n media get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
