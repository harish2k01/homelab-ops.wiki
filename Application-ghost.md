# ghost

Publishes the blog and provides ActivityPub/Network routing alongside persistent content and MySQL.

**Use:** In use.  
**Namespace:** `ghost`. **Argo CD project:** `default`.

Application definition: [argocd-apps/ghost.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/ghost.yaml).

## Request path and application state

The main Ghost service listens on port 2368. Its HTTPRoute attaches to the
`websecure` listener of `traefik/traefik-gateway`. Ingress is explicitly disabled;
Gateway API is the configured HTTP entry point.

Ghost content and MySQL use separate Longhorn claims. The supplied values enable
MySQL with a referenced `ghost-mysql-secret`, while `ghost-secret` supplies the
SMTP password. SMTP host/port are configuration; the account and credential
values are excluded from this page. The Deployment uses a Recreate strategy,
which is relevant when changing a single-writer persistent workload.

ActivityPub is enabled and targets Ghost's hosted ActivityPub service. The chart
adds the routing/proxy behavior needed by Ghost Network alongside the main site.
A working blog homepage and a working Network/ActivityPub route are separate
verification points. The Application ignores claim-template label differences on
the MySQL StatefulSet and enables RespectIgnoreDifferences, avoiding a chart label
change being treated as a reason to replace persistent database state.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=ghost` | `0.2.3` | `ghost` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `ghost` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/ghost` | `main` | `ghost` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`, `RespectIgnoreDifferences=true`.

Ignored-difference rules are declared for:
- apps/StatefulSet ghost-mysql; paths: /spec/volumeClaimTemplates/0/metadata/labels

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/ghost/values.yaml

[charts/ghost/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/ghost/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `ghost` |
| `image.tag` | `6.37.0` |
| `image.pullPolicy` | `IfNotPresent` |
| `podSecurityContext.fsGroup` | `1000` |
| `podSecurityContext.fsGroupChangePolicy` | `OnRootMismatch` |
| `securityContext.allowPrivilegeEscalation` | `False` |
| `securityContext.capabilities.drop[0]` | `ALL` |
| `securityContext.runAsNonRoot` | `True` |
| `securityContext.runAsUser` | `1000` |
| `securityContext.runAsGroup` | `1000` |
| `securityContext.seccompProfile.type` | `RuntimeDefault` |
| `deployment.strategy.type` | `Recreate` |
| `env.url` | `https://harish2k01.in` |
| `env.NODE_ENV` | `production` |
| `env.mail__transport` | `SMTP` |
| `env.mail__options__host` | `smtp.gmail.com` |
| `env.mail__options__port` | `587` |
| `env.mail__options__auth__user` | `[contact/account identifier omitted]` |
| `env.mail__from` | `Tech Insights` |
| `secretEnv.existingSecret.name` | `ghost-secret` |
| `secretEnv.existingSecret.keys[0].envName` | `mail__options__auth__pass` |
| `secretEnv.existingSecret.keys[0].secretKey` | `mail__options__auth__pass` |
| `secretEnv.existingSecret.keys[0].optional` | `False` |
| `mysql.enabled` | `True` |
| `mysql.image.repository` | `mysql` |
| `mysql.image.tag` | `9.7` |
| `mysql.image.pullPolicy` | `IfNotPresent` |
| `mysql.auth.database` | `ghost` |
| `mysql.auth.username` | `ghost` |
| `mysql.auth.existingSecret` | `ghost-mysql-secret` |
| `mysql.persistence.enabled` | `True` |
| `mysql.persistence.accessModes[0]` | `ReadWriteOnce` |
| `mysql.persistence.size` | `1Gi` |
| `mysql.persistence.storageClassName` | `longhorn` |
| `mysql.podSecurityContext.fsGroup` | `1000` |
| `mysql.podSecurityContext.fsGroupChangePolicy` | `OnRootMismatch` |
| `mysql.securityContext.allowPrivilegeEscalation` | `False` |
| `mysql.securityContext.capabilities.drop[0]` | `ALL` |
| `mysql.securityContext.runAsNonRoot` | `True` |
| `mysql.securityContext.runAsUser` | `1000` |
| `mysql.securityContext.runAsGroup` | `1000` |
| `mysql.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `mysql.resources.requests.cpu` | `100m` |
| `mysql.resources.requests.memory` | `256Mi` |
| `mysql.resources.limits.cpu` | `500m` |
| `mysql.resources.limits.memory` | `1Gi` |
| `persistence.content.enabled` | `True` |
| `persistence.content.accessModes[0]` | `ReadWriteOnce` |
| `persistence.content.size` | `2Gi` |
| `persistence.content.storageClassName` | `longhorn` |
| `service.type` | `ClusterIP` |
| `service.port` | `2368` |
| `ingress.enabled` | `False` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `harish2k01.in` |
| `resources.requests.cpu` | `100m` |
| `resources.requests.memory` | `256Mi` |
| `resources.limits.cpu` | `500m` |
| `resources.limits.memory` | `768Mi` |
| `startupProbe.tcpSocket.port` | `http` |
| `livenessProbe.tcpSocket.port` | `http` |
| `readinessProbe.tcpSocket.port` | `http` |
| `activityPub.enabled` | `True` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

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
| SealedSecret | `ghost-mysql-secret` | Encrypted credential delivery; payload omitted. | [manifests/ghost/ghost-mysql-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/ghost/ghost-mysql-secret.yaml) |
| SealedSecret | `ghost-secret` | Encrypted credential delivery; payload omitted. | [manifests/ghost/ghost-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/ghost/ghost-secret.yaml) |

## Operations

```sh
argocd app get ghost
argocd app diff ghost
kubectl -n ghost get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
