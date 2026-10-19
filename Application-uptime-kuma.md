# uptime-kuma

Service-availability monitoring UI. Monitor definitions configured inside the application are not represented by the Helm release alone.

**Use:** In use.  
**Namespace:** `monitoring`. **Argo CD project:** `default`.

Application definition: [argocd-apps/uptime-kuma.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/uptime-kuma.yaml).

## Deployment versus monitor definitions

This Application deploys the monitoring service and its exposure/persistence
configuration. Individual monitor URLs, alert channels, historical checks, and
notification credentials are application state. The Helm release does not prove
which checks are configured or that their destinations are healthy.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=uptime-kuma` | `0.1.2` | `uptime-kuma` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `uptime-kuma` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/uptime-kuma` | `main` | `uptime-kuma` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`, `RespectIgnoreDifferences=true`.

Ignored-difference rules are declared for:
- apps/StatefulSet uptime-kuma-db; paths: /spec/volumeClaimTemplates

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/uptime-kuma/values.yaml

[charts/uptime-kuma/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/uptime-kuma/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `louislam/uptime-kuma` |
| `image.pullPolicy` | `IfNotPresent` |
| `image.tag` | `2.2.1-slim` |
| `podSecurityContext.fsGroup` | `1000` |
| `service.type` | `ClusterIP` |
| `service.port` | `3001` |
| `ingress.enabled` | `False` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `uptimekuma.k8s.harish2k01.xyz` |
| `httpRoute.rules[0].matches[0].path.type` | `PathPrefix` |
| `httpRoute.rules[0].matches[0].path.value` | `/` |
| `database.mariadb.enabled` | `True` |
| `database.mariadb.image.repository` | `mariadb` |
| `database.mariadb.image.pullPolicy` | `IfNotPresent` |
| `database.mariadb.image.tag` | `11` |
| `database.mariadb.service.port` | `3306` |
| `database.mariadb.auth.database` | `uptime_kuma` |
| `database.mariadb.auth.username` | `uptime_kuma` |
| `database.mariadb.auth.existingSecret` | `uptime-kuma-secret` |
| `database.mariadb.persistence.enabled` | `True` |
| `database.mariadb.persistence.storageClassName` | `longhorn` |
| `database.mariadb.persistence.accessModes[0]` | `ReadWriteOnce` |
| `database.mariadb.persistence.size` | `2Gi` |
| `database.mariadb.podSecurityContext.runAsUser` | `1000` |
| `database.mariadb.podSecurityContext.runAsGroup` | `1000` |
| `database.mariadb.podSecurityContext.fsGroup` | `1000` |
| `database.mariadb.healthcheck.enabled` | `True` |
| `database.mariadb.healthcheck.interval` | `5s` |
| `database.external.enabled` | `False` |
| `database.external.type` | `mariadb` |
| `database.external.port` | `3306` |
| `database.external.database` | `uptime_kuma` |
| `persistence.enabled` | `True` |
| `persistence.storageClassName` | `longhorn` |
| `persistence.accessModes[0]` | `ReadWriteOnce` |
| `persistence.size` | `2Gi` |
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
- `database.mariadb.nodeSelector`
- `database.mariadb.persistence.existingClaim`
- `database.mariadb.resources`
- `ingress.annotations`
- `ingress.className`
- `ingress.hosts`
- `ingress.tls`
- `nodeSelector`
- `persistence.existingClaim`
- `resources`
- `tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| SealedSecret | `uptime-kuma-secret` | Encrypted credential delivery; payload omitted. | [manifests/uptime-kuma/uptime-kuma-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/uptime-kuma/uptime-kuma-secret.yaml) |
| SealedSecret | `uptimekuma-api-key-secret` | Encrypted credential delivery; payload omitted. | [manifests/uptime-kuma/uptimekuma-api-key-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/uptime-kuma/uptimekuma-api-key-secret.yaml) |
| ScrapeConfig | `uptime-kuma-scrape-config` | Prometheus monitoring integration; target selectors/rules are in the linked source. | [manifests/uptime-kuma/uptimekuma-scrapeconfig.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/uptime-kuma/uptimekuma-scrapeconfig.yaml) |

## Operations

```sh
argocd app get uptime-kuma
argocd app diff uptime-kuma
kubectl -n monitoring get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
