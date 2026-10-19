# umami

Website analytics service with chart-configured storage/database and separately supplied application credentials.

**Use:** In use.  
**Namespace:** `umami`. **Argo CD project:** `default`.

Application definition: [argocd-apps/umami.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/umami.yaml).

## Analytics service

The Service listens on port 3000 and the supplied values enable an HTTPRoute.
Database settings and Secret integration are declared with the chart's values and
supporting manifests. Site registration, tracking identifiers, collected events,
and user accounts are application state rather than a list of Kubernetes objects.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=umami` | `0.1.0` | `umami` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `umami` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/umami` | `main` | `umami` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/umami/values.yaml

[charts/umami/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/umami/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `ghcr.io/umami-software/umami` |
| `image.tag` | `3.1.0` |
| `image.pullPolicy` | `IfNotPresent` |
| `service.type` | `ClusterIP` |
| `service.port` | `3000` |
| `service.targetPort` | `3000` |
| `ingress.enabled` | `False` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `umami.harish2k01.xyz` |
| `database.postgresql.enabled` | `True` |
| `database.postgresql.image.repository` | `postgres` |
| `database.postgresql.image.pullPolicy` | `IfNotPresent` |
| `database.postgresql.image.tag` | `15-alpine` |
| `database.postgresql.auth.database` | `umami` |
| `database.postgresql.auth.username` | `umami` |
| `database.postgresql.auth.existingSecret` | `umami-postgresql-secret` |
| `database.postgresql.persistence.enabled` | `True` |
| `database.postgresql.persistence.accessModes[0]` | `ReadWriteOnce` |
| `database.postgresql.persistence.size` | `1Gi` |
| `database.postgresql.persistence.storageClassName` | `longhorn` |
| `database.postgresql.resources.requests.cpu` | `100m` |
| `database.postgresql.resources.requests.memory` | `256Mi` |
| `database.postgresql.resources.limits.cpu` | `500m` |
| `database.postgresql.resources.limits.memory` | `1Gi` |
| `database.postgresql.podSecurityContext.runAsNonRoot` | `True` |
| `database.postgresql.podSecurityContext.runAsUser` | `1000` |
| `database.postgresql.podSecurityContext.runAsGroup` | `1000` |
| `database.postgresql.podSecurityContext.fsGroup` | `1000` |
| `database.postgresql.podSecurityContext.fsGroupChangePolicy` | `OnRootMismatch` |
| `database.external.enabled` | `False` |
| `umami.secrets.existingSecret` | `umami-app-secret` |
| `umami.env.PORT` | `3000` |
| `umami.env.DISABLE_TELEMETRY` | `1` |
| `umami.env.APP_URL` | `https://umami.harish2k01.xyz` |
| `umami.resources.requests.cpu` | `100m` |
| `umami.resources.requests.memory` | `256Mi` |
| `umami.resources.limits.cpu` | `500m` |
| `umami.resources.limits.memory` | `768Mi` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `database.external.enabled`
- `ingress.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `affinity`
- `nodeSelector`
- `tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| SealedSecret | `umami-app-secret` | Encrypted credential delivery; payload omitted. | [manifests/umami/umami-app-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/umami/umami-app-secret.yaml) |
| SealedSecret | `umami-postgresql-secret` | Encrypted credential delivery; payload omitted. | [manifests/umami/umami-postgresql-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/umami/umami-postgresql-secret.yaml) |

## Operations

```sh
argocd app get umami
argocd app diff umami
kubectl -n umami get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
