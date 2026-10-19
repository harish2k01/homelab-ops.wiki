# firefly-iii

Personal-finance application with its chart-managed database and scheduled application tasks.

**Use:** In use.  
**Namespace:** `firefly-iii`. **Argo CD project:** `default`.

Application definition: [argocd-apps/firefly-iii.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/firefly-iii.yaml).

## Persistent application state

The Service exposes port 80 and targets the application on 8080. HTTPRoute is
enabled. Uploads have a dedicated 1 Gi Longhorn claim, and the chart supplies
database and scheduled-task settings under `postgres`, `cronjob`, and `firefly`.
Supporting SealedSecrets supply sensitive runtime inputs.

The financial records are application/database state, not chart configuration.
The wiki describes deployment and dependencies only; account data, credentials,
transactions, and any external financial connection details are excluded.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=firefly-iii` | `0.1.3` | `firefly-iii` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `firefly-iii` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/firefly-iii` | `main` | `firefly-iii` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/firefly-iii/values.yaml

[charts/firefly-iii/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/firefly-iii/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `fireflyiii/core` |
| `image.pullPolicy` | `IfNotPresent` |
| `image.tag` | `version-6.6.6` |
| `service.type` | `ClusterIP` |
| `service.port` | `80` |
| `service.targetPort` | `8080` |
| `ingress.enabled` | `False` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `firefly.k8s.harish2k01.xyz` |
| `httpRoute.rules[0].matches[0].path.type` | `PathPrefix` |
| `httpRoute.rules[0].matches[0].path.value` | `/` |
| `persistence.upload.enabled` | `True` |
| `persistence.upload.storageClassName` | `longhorn` |
| `persistence.upload.accessModes[0]` | `ReadWriteOnce` |
| `persistence.upload.size` | `1Gi` |
| `postgres.enabled` | `True` |
| `postgres.image.repository` | `postgres` |
| `postgres.image.pullPolicy` | `IfNotPresent` |
| `postgres.image.tag` | `16-alpine` |
| `postgres.service.port` | `5432` |
| `postgres.auth.database` | `firefly` |
| `postgres.auth.username` | `firefly` |
| `postgres.persistence.enabled` | `True` |
| `postgres.persistence.storageClassName` | `longhorn` |
| `postgres.persistence.accessModes[0]` | `ReadWriteOnce` |
| `postgres.persistence.size` | `1Gi` |
| `postgres.podSecurityContext.runAsUser` | `1000` |
| `postgres.podSecurityContext.runAsGroup` | `1000` |
| `postgres.podSecurityContext.fsGroup` | `1000` |
| `cronjob.enabled` | `True` |
| `cronjob.schedule` | `0 3 * * *` |
| `cronjob.image.repository` | `curlimages/curl` |
| `cronjob.image.pullPolicy` | `IfNotPresent` |
| `cronjob.image.tag` | `8.21.0` |
| `firefly.env.APP_ENV` | `production` |
| `firefly.env.APP_DEBUG` | `false` |
| `firefly.env.SITE_OWNER` | `[contact/account identifier omitted]` |
| `firefly.env.DEFAULT_LANGUAGE` | `en_US` |
| `firefly.env.DEFAULT_LOCALE` | `equal` |
| `firefly.env.TZ` | `Asia/Kolkata` |
| `firefly.env.TRUSTED_PROXIES` | `**` |
| `firefly.env.LOG_CHANNEL` | `stack` |
| `firefly.env.APP_LOG_LEVEL` | `notice` |
| `firefly.env.AUDIT_LOG_LEVEL` | `emergency` |
| `firefly.env.PGSQL_SSL_MODE` | `prefer` |
| `firefly.env.PGSQL_SSL_ROOT_CERT` | `null` |
| `firefly.env.PGSQL_SSL_CERT` | `null` |
| `firefly.env.PGSQL_SSL_KEY` | `null` |
| `firefly.env.PGSQL_SSL_CRL_FILE` | `null` |
| `firefly.env.PGSQL_SCHEMA` | `public` |
| `firefly.env.CACHE_DRIVER` | `file` |
| `firefly.env.SESSION_DRIVER` | `file` |
| `firefly.env.REDIS_SCHEME` | `tcp` |
| `firefly.env.REDIS_HOST` | `127.0.0.1` |
| `firefly.env.REDIS_PORT` | `6379` |
| `firefly.env.REDIS_DB` | `0` |
| `firefly.env.REDIS_CACHE_DB` | `1` |
| `firefly.env.COOKIE_PATH` | `/` |
| `firefly.env.COOKIE_SECURE` | `false` |
| `firefly.env.COOKIE_SAMESITE` | `lax` |
| `firefly.env.MAIL_MAILER` | `smtp` |
| `firefly.env.MAIL_HOST` | `smtp.mail.me.com` |
| `firefly.env.MAIL_PORT` | `587` |
| `firefly.env.MAIL_FROM` | `[contact/account identifier omitted]` |
| `firefly.env.MAIL_ENCRYPTION` | `ssl` |
| `firefly.env.MAIL_ALLOW_SELF_SIGNED` | `false` |
| `firefly.env.MAIL_VERIFY_PEER` | `true` |
| `firefly.env.MAIL_VERIFY_PEER_NAME` | `true` |
| `firefly.env.MAILGUN_ENDPOINT` | `api.mailgun.net` |
| `firefly.env.SEND_ERROR_MESSAGE` | `false` |
| `firefly.env.MAP_DEFAULT_LAT` | `51.983333` |
| `firefly.env.MAP_DEFAULT_LONG` | `5.916667` |
| `firefly.env.MAP_DEFAULT_ZOOM` | `6` |
| `firefly.env.AUTHENTICATION_GUARD` | `web` |
| `firefly.env.AUTHENTICATION_GUARD_HEADER` | `REMOTE_USER` |
| `firefly.env.AUTHENTICATION_GUARD_EMAIL` | `[contact/account identifier omitted]` |
| `firefly.env.DISABLE_FRAME_HEADER` | `false` |
| `firefly.env.DISABLE_CSP_HEADER` | `false` |
| `firefly.env.DKR_CHECK_SQLITE` | `true` |
| `firefly.env.APP_NAME` | `FireflyIII` |
| `firefly.env.BROADCAST_DRIVER` | `log` |
| `firefly.env.QUEUE_DRIVER` | `sync` |
| `firefly.env.CACHE_PREFIX` | `firefly` |
| `firefly.env.FIREFLY_III_LAYOUT` | `v1` |
| `firefly.env.APP_URL` | `https://firefly.k8s.harish2k01.xyz` |
| `firefly.secrets.existingSecret` | `firefly-iii-secret` |
| `firefly.podSecurityContext.fsGroup` | `1000` |
| `firefly.livenessProbe.httpGet.path` | `/health` |
| `firefly.livenessProbe.httpGet.port` | `http` |
| `firefly.readinessProbe.httpGet.path` | `/health` |
| `firefly.readinessProbe.httpGet.port` | `http` |
| `firefly.startupProbe.httpGet.path` | `/health` |
| `firefly.startupProbe.httpGet.port` | `http` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `ingress.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `cronjob.resources`
- `firefly.affinity`
- `firefly.nodeSelector`
- `firefly.resources`
- `firefly.tolerations`
- `ingress.annotations`
- `ingress.className`
- `ingress.hosts`
- `ingress.tls`
- `persistence.upload.existingClaim`
- `postgres.nodeSelector`
- `postgres.persistence.existingClaim`
- `postgres.resources`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| SealedSecret | `firefly-iii-secret` | Encrypted credential delivery; payload omitted. | [manifests/firefly-iii/firefly-iii-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/firefly-iii/firefly-iii-secret.yaml) |

## Operations

```sh
argocd app get firefly-iii
argocd app diff firefly-iii
kubectl -n firefly-iii get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
