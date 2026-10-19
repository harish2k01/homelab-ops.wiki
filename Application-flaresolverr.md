# flaresolverr

Browser-backed challenge-solving endpoint available to compatible media indexer integrations.

**Use:** In use.  
**Namespace:** `media`. **Argo CD project:** `default`.

Application definition: [argocd-apps/flaresolverr.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/flaresolverr.yaml).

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
| 1 | https://harish2k01.github.io/helm-charts | `chart=flaresolverr` | `0.1.2` | `flaresolverr` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `flaresolverr` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/flaresolverr/values.yaml

[charts/flaresolverr/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/flaresolverr/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `env.LOG_LEVEL` | `info` |
| `env.LOG_HTML` | `false` |
| `env.CAPTCHA_SOLVER` | `none` |
| `env.TZ` | `Asia/Kolkata` |
| `persistence.config.enabled` | `False` |
| `httpRoute.enabled` | `False` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `httpRoute.enabled`
- `persistence.config.enabled`

</details>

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
argocd app get flaresolverr
argocd app diff flaresolverr
kubectl -n media get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
