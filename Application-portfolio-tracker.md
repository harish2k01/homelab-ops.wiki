# portfolio-tracker

Portfolio tracking application with chart-configured database and Secret integration.

**Use:** In use.  
**Namespace:** `portfolio-tracker`. **Argo CD project:** `default`.

Application definition: [argocd-apps/portfolio-tracker.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/portfolio-tracker.yaml).

## Application and PostgreSQL integration

The supplied values enable the chart's PostgreSQL deployment on port 5432 with a
2 Gi Longhorn claim. The external-database mode is explicitly disabled. Database
credentials come from `portfolio-tracker-postgresql-secret`; application auth and
optional SMTP credentials come from `portfolio-tracker-app-secret`.

The application has its own public/base URL and SMTP transport settings, while
credentials stay outside these docs. The PostgreSQL workload, application
workload, and route are separate parts of the same chart configuration. A database
connection failure can leave the web process running while application requests
still fail; Secret references and database readiness are part of diagnosis.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=portfolio-tracker` | `0.1.0` | `portfolio-tracker` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `portfolio-tracker` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/portfolio-tracker/values.yaml

[charts/portfolio-tracker/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/portfolio-tracker/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `ghcr.io/harish2k01/portfolio-tracker` |
| `image.tag` | `0.1.0` |
| `image.pullPolicy` | `IfNotPresent` |
| `securityContext.allowPrivilegeEscalation` | `False` |
| `securityContext.capabilities.drop[0]` | `ALL` |
| `securityContext.seccompProfile.type` | `RuntimeDefault` |
| `service.type` | `ClusterIP` |
| `service.port` | `3000` |
| `service.targetPort` | `3000` |
| `ingress.enabled` | `False` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `portfolio-tracker.k8s.harish2k01.xyz` |
| `httpRoute.rules[0].matches[0].path.type` | `PathPrefix` |
| `httpRoute.rules[0].matches[0].path.value` | `/` |
| `database.postgresql.enabled` | `True` |
| `database.postgresql.image.repository` | `postgres` |
| `database.postgresql.image.pullPolicy` | `IfNotPresent` |
| `database.postgresql.image.tag` | `16-alpine` |
| `database.postgresql.service.port` | `5432` |
| `database.postgresql.auth.database` | `portfolio_tracker` |
| `database.postgresql.auth.username` | `portfolio_tracker` |
| `database.postgresql.auth.existingSecret` | `portfolio-tracker-postgresql-secret` |
| `database.postgresql.persistence.enabled` | `True` |
| `database.postgresql.persistence.storageClassName` | `longhorn` |
| `database.postgresql.persistence.accessModes[0]` | `ReadWriteOnce` |
| `database.postgresql.persistence.size` | `2Gi` |
| `database.postgresql.resources.requests.cpu` | `100m` |
| `database.postgresql.resources.requests.memory` | `256Mi` |
| `database.postgresql.resources.limits.cpu` | `500m` |
| `database.postgresql.resources.limits.memory` | `1Gi` |
| `database.postgresql.healthcheck.enabled` | `True` |
| `database.postgresql.healthcheck.interval` | `10s` |
| `database.external.enabled` | `False` |
| `portfolioTracker.secrets.existingSecret` | `portfolio-tracker-app-secret` |
| `portfolioTracker.env.NEXTAUTH_URL` | `https://portfolio-tracker.k8s.harish2k01.xyz` |
| `portfolioTracker.env.APP_BASE_URL` | `https://portfolio-tracker.k8s.harish2k01.xyz` |
| `portfolioTracker.env.SMTP_HOST` | `smtp.mail.me.com` |
| `portfolioTracker.env.SMTP_PORT` | `587` |
| `portfolioTracker.env.SMTP_FROM` | `[contact/account identifier omitted]` |
| `portfolioTracker.env.SMTP_SECURE` | `false` |
| `portfolioTracker.resources.requests.cpu` | `100m` |
| `portfolioTracker.resources.requests.memory` | `256Mi` |
| `portfolioTracker.resources.limits.cpu` | `750m` |
| `portfolioTracker.resources.limits.memory` | `1Gi` |
| `livenessProbe.httpGet.path` | `/` |
| `livenessProbe.httpGet.port` | `http` |
| `readinessProbe.httpGet.path` | `/` |
| `readinessProbe.httpGet.port` | `http` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `database.external.enabled`
- `ingress.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `affinity`
- `database.external.existingSecret`
- `database.postgresql.affinity`
- `database.postgresql.nodeSelector`
- `database.postgresql.persistence.existingClaim`
- `database.postgresql.tolerations`
- `ingress.annotations`
- `ingress.className`
- `ingress.hosts`
- `ingress.tls`
- `nodeSelector`
- `tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get portfolio-tracker
argocd app diff portfolio-tracker
kubectl -n portfolio-tracker get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
