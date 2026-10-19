# renovate

Runs scheduled dependency discovery and opens version-update PRs for repository-managed dependencies.

**Use:** In use.  
**Namespace:** `renovate`. **Argo CD project:** `default`.

Application definition: [argocd-apps/renovate.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/renovate.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://renovatebot.github.io/helm-charts | `chart=renovate` | `46.138.0` | `renovate` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `renovate` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/renovate` | `main` | `renovate` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/renovate/values.yaml

[charts/renovate/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/renovate/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `cronjob.schedule` | `0 */6 * * *` |
| `cronjob.timeZone` | `Asia/Kolkata` |
| `image.registry` | `ghcr.io` |
| `image.repository` | `renovatebot/renovate` |
| `image.tag` | `43.150.0` |
| `image.pullPolicy` | `IfNotPresent` |
| `image.useFull` | `False` |
| `renovate.persistence.cache.enabled` | `False` |
| `renovate.persistence.cache.storageSize` | `512Mi` |
| `ssh_config.enabled` | `False` |
| `envFrom[0].secretRef.name` | `renovate-github-app` |
| `env.RENOVATE_PLATFORM` | `github` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `renovate.persistence.cache.enabled`
- `ssh_config.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `affinity`
- `existingSecret`
- `nodeSelector`
- `renovate.existingConfigFile`
- `resources`
- `ssh_config.existingSecret`
- `tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| SealedSecret | `renovate-github-app` | Encrypted credential delivery; payload omitted. | [manifests/renovate/renovate-github-app-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/renovate/renovate-github-app-secret.yaml) |

## Operations

```sh
argocd app get renovate
argocd app diff renovate
kubectl -n renovate get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
