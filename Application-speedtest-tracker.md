# speedtest-tracker

Scheduled connectivity/speed-test tracking with persistent application configuration and supporting Secret resources.

**Use:** In use.  
**Namespace:** `monitoring`. **Argo CD project:** `default`.

Application definition: [argocd-apps/speedtest-tracker.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/speedtest-tracker.yaml).

## Measurement and storage

The Service exposes HTTP on port 80 and the supplied values enable an HTTPRoute.
Application configuration and sensitive inputs are supplemented by the resources
under `manifests/speedtest-tracker`. Scheduled tests and the retained measurement
history are distinct from Kubernetes readiness; a healthy UI does not imply that
the latest connectivity test succeeded.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=speedtest-tracker` | `0.1.3` | `speedtest-tracker` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `speedtest-tracker` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/speedtest-tracker` | `main` | `speedtest-tracker` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/speedtest-tracker/values.yaml

[charts/speedtest-tracker/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/speedtest-tracker/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `lscr.io/linuxserver/speedtest-tracker` |
| `image.pullPolicy` | `IfNotPresent` |
| `image.tag` | `1.14.0` |
| `service.type` | `ClusterIP` |
| `service.port` | `80` |
| `service.targetPort` | `80` |
| `ingress.enabled` | `False` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `speedtest.k8s.harish2k01.xyz` |
| `httpRoute.rules[0].matches[0].path.type` | `PathPrefix` |
| `httpRoute.rules[0].matches[0].path.value` | `/` |
| `database.mariadb.enabled` | `False` |
| `database.mariadb.image.repository` | `mariadb` |
| `database.mariadb.image.pullPolicy` | `IfNotPresent` |
| `database.mariadb.image.tag` | `11` |
| `database.mariadb.service.port` | `3306` |
| `database.mariadb.auth.database` | `speedtest_tracker` |
| `database.mariadb.auth.username` | `speedtest_tracker` |
| `database.mariadb.persistence.enabled` | `True` |
| `database.mariadb.persistence.accessModes[0]` | `ReadWriteOnce` |
| `database.mariadb.persistence.size` | `10Gi` |
| `database.mariadb.healthcheck.enabled` | `True` |
| `database.mariadb.healthcheck.interval` | `5s` |
| `database.mysql.enabled` | `False` |
| `database.mysql.image.repository` | `mysql` |
| `database.mysql.image.pullPolicy` | `IfNotPresent` |
| `database.mysql.image.tag` | `8` |
| `database.mysql.service.port` | `3306` |
| `database.mysql.auth.database` | `speedtest_tracker` |
| `database.mysql.auth.username` | `speedtest_tracker` |
| `database.mysql.persistence.enabled` | `True` |
| `database.mysql.persistence.accessModes[0]` | `ReadWriteOnce` |
| `database.mysql.persistence.size` | `10Gi` |
| `database.mysql.healthcheck.enabled` | `True` |
| `database.mysql.healthcheck.interval` | `5s` |
| `database.postgresql.enabled` | `False` |
| `database.postgresql.image.repository` | `postgres` |
| `database.postgresql.image.pullPolicy` | `IfNotPresent` |
| `database.postgresql.image.tag` | `18` |
| `database.postgresql.service.port` | `5432` |
| `database.postgresql.auth.database` | `speedtest_tracker` |
| `database.postgresql.auth.username` | `speedtest_tracker` |
| `database.postgresql.persistence.enabled` | `True` |
| `database.postgresql.persistence.accessModes[0]` | `ReadWriteOnce` |
| `database.postgresql.persistence.size` | `10Gi` |
| `database.postgresql.healthcheck.enabled` | `True` |
| `database.postgresql.healthcheck.interval` | `10s` |
| `database.external.enabled` | `False` |
| `database.external.type` | `mysql` |
| `database.external.database` | `speedtest_tracker` |
| `speedtestTracker.secrets.existingSecret` | `speedtest-tracker-secret` |
| `speedtestTracker.persistence.enabled` | `True` |
| `speedtestTracker.persistence.storageClassName` | `longhorn` |
| `speedtestTracker.persistence.accessModes[0]` | `ReadWriteOnce` |
| `speedtestTracker.persistence.size` | `1Gi` |
| `speedtestTracker.persistence.mountPath` | `/config` |
| `speedtestTracker.env.PUID` | `1000` |
| `speedtestTracker.env.PGID` | `1000` |
| `speedtestTracker.env.TZ` | `Asia/Kolkata` |
| `speedtestTracker.env.APP_NAME` | `Speedtest Tracker` |
| `speedtestTracker.env.APP_ENV` | `production` |
| `speedtestTracker.env.APP_DEBUG` | `false` |
| `speedtestTracker.env.APP_URL` | `https://speedtest.k8s.harish2k01.xyz` |
| `speedtestTracker.env.APP_LOCALE` | `en` |
| `speedtestTracker.env.APP_FALLBACK_LOCALE` | `en` |
| `speedtestTracker.env.APP_TIMEZONE` | `Asia/Kolkata` |
| `speedtestTracker.env.DISPLAY_TIMEZONE` | `Asia/Kolkata` |
| `speedtestTracker.env.DATETIME_FORMAT` | `M. j, Y g:ia` |
| `speedtestTracker.env.CHART_DATETIME_FORMAT` | `M. j - G:i` |
| `speedtestTracker.env.CHART_BEGIN_AT_ZERO` | `true` |
| `speedtestTracker.env.CONTENT_WIDTH` | `7xl` |
| `speedtestTracker.env.DB_CONNECTION` | `sqlite` |
| `speedtestTracker.env.SPEEDTEST_SCHEDULE` | `0 */3 * * *` |
| `speedtestTracker.env.SPEEDTEST_EXTERNAL_IP_URL` | `https://icanhazip.com` |
| `speedtestTracker.env.SPEEDTEST_INTERNET_CHECK_HOSTNAME` | `one.one.one.one` |
| `speedtestTracker.env.PUBLIC_DASHBOARD` | `false` |
| `speedtestTracker.env.DEFAULT_CHART_RANGE` | `24h` |
| `speedtestTracker.env.PRUNE_RESULTS_OLDER_THAN` | `90` |
| `speedtestTracker.env.THRESHOLD_ENABLED` | `false` |
| `speedtestTracker.env.THRESHOLD_DOWNLOAD` | `0` |
| `speedtestTracker.env.THRESHOLD_UPLOAD` | `0` |
| `speedtestTracker.env.THRESHOLD_PING` | `0` |
| `speedtestTracker.env.ADMIN_NAME` | `admin` |
| `speedtestTracker.env.ADMIN_EMAIL` | `[contact/account identifier omitted]` |
| `speedtestTracker.env.API_RATE_LIMIT` | `60` |
| `speedtestTracker.env.API_MAX_RESULTS` | `500` |
| `speedtestTracker.env.MAIL_MAILER` | `log` |
| `speedtestTracker.env.MAIL_PORT` | `587` |
| `speedtestTracker.env.MAIL_FROM_ADDRESS` | `[contact/account identifier omitted]` |
| `speedtestTracker.env.MAIL_FROM_NAME` | `Speedtest Tracker` |
| `livenessProbe.httpGet.path` | `/` |
| `livenessProbe.httpGet.port` | `http` |
| `readinessProbe.httpGet.path` | `/` |
| `readinessProbe.httpGet.port` | `http` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `database.external.enabled`
- `database.mariadb.enabled`
- `database.mysql.enabled`
- `database.postgresql.enabled`
- `ingress.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `affinity`
- `database.external.existingSecret`
- `database.mariadb.auth.existingSecret`
- `database.mariadb.nodeSelector`
- `database.mariadb.persistence.existingClaim`
- `database.mariadb.resources`
- `database.mysql.auth.existingSecret`
- `database.mysql.nodeSelector`
- `database.mysql.persistence.existingClaim`
- `database.mysql.resources`
- `database.postgresql.auth.existingSecret`
- `database.postgresql.nodeSelector`
- `database.postgresql.persistence.existingClaim`
- `database.postgresql.resources`
- `ingress.annotations`
- `ingress.className`
- `ingress.hosts`
- `ingress.tls`
- `nodeSelector`
- `speedtestTracker.persistence.existingClaim`
- `speedtestTracker.resources`
- `tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| SealedSecret | `speedtest-tracker-secret` | Encrypted credential delivery; payload omitted. | [manifests/speedtest-tracker/speedtest-tracker-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/speedtest-tracker/speedtest-tracker-secret.yaml) |

## Operations

```sh
argocd app get speedtest-tracker
argocd app diff speedtest-tracker
kubectl -n monitoring get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
