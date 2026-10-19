# cloudnative-pg

Installs the PostgreSQL operator used by the declared Immich and SonarQube database clusters.

**Use:** In use.  
**Namespace:** `cloudnative-pg`. **Argo CD project:** `default`.

Application definition: [argocd-apps/cloudnative-pg.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/cloudnative-pg.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://cloudnative-pg.io/charts | `chart=cloudnative-pg` | `0.29.0` | `cloudnative-pg` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `cloudnative-pg` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`, `ServerSideApply=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/cloudnative-pg/values.yaml

[charts/cloudnative-pg/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/cloudnative-pg/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `ghcr.io/cloudnative-pg/cloudnative-pg` |
| `image.pullPolicy` | `IfNotPresent` |
| `webhook.port` | `9443` |
| `containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `containerSecurityContext.runAsUser` | `10001` |
| `containerSecurityContext.runAsGroup` | `10001` |
| `containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `podSecurityContext.runAsNonRoot` | `True` |
| `podSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `service.type` | `ClusterIP` |
| `service.name` | `cnpg-webhook-service` |
| `service.port` | `443` |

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
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get cloudnative-pg
argocd app diff cloudnative-pg
kubectl -n cloudnative-pg get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
