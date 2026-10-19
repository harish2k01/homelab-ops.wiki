# sonarqube

Code-quality service using a separately declared CloudNativePG PostgreSQL cluster.

**Use:** In use.  
**Namespace:** `sonarqube`. **Argo CD project:** `default`.

Application definition: [argocd-apps/sonarqube.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/sonarqube.yaml).

## Database and readiness

The application runs in the `sonarqube` namespace. Its PostgreSQL cluster is
declared separately in `manifests/sonarqube/database.yaml`, under CloudNativePG.
The values expose JDBC override settings, persistence, probes, resource budgets,
and the optional HTTPRoute/Ingress paths; their selected state is listed below.

SonarQube startup can involve database migrations and search-engine readiness.
The Deployment/StatefulSet being created is an earlier signal than the service
becoming ready. Troubleshooting follows the application logs, PostgreSQL Cluster
conditions, PVC binding, and the configured readiness/startup probes. The GitHub
repository does not contain the contents of the SonarQube projects or their
analysis history.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://SonarSource.github.io/helm-chart-sonarqube | `chart=sonarqube` | `2026.4.0` | `sonarqube` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `sonarqube` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/sonarqube` | `main` | `sonarqube` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`, `ServerSideApply=true`.

Ignored-difference rules are declared for:
- gateway.networking.k8s.io/HTTPRoute sonarqube-sonarqube-http-route; paths: /spec/parentRefs/0/group, /spec/parentRefs/0/kind, /spec/rules/0/backendRefs/0/group, /spec/rules/0/backendRefs/0/kind, /spec/rules/0/backendRefs/0/weight

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/sonarqube/values.yaml

[charts/sonarqube/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/sonarqube/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `deploymentStrategy.type` | `Recreate` |
| `OpenShift.enabled` | `False` |
| `OpenShift.route.enabled` | `False` |
| `OpenShift.route.host` | `sonarqube.your-org.com` |
| `OpenShift.route.path` | `/` |
| `community.enabled` | `True` |
| `image.repository` | `sonarqube` |
| `image.pullPolicy` | `IfNotPresent` |
| `securityContext.fsGroup` | `0` |
| `containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `containerSecurityContext.runAsNonRoot` | `True` |
| `containerSecurityContext.runAsUser` | `1000` |
| `containerSecurityContext.runAsGroup` | `0` |
| `containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `service.type` | `ClusterIP` |
| `service.externalPort` | `9000` |
| `service.internalPort` | `9000` |
| `networkPolicy.enabled` | `False` |
| `ingress-nginx.enabled` | `False` |
| `httproute.enabled` | `True` |
| `httproute.gateway` | `traefik-gateway` |
| `httproute.gatewayNamespace` | `traefik` |
| `httproute.hostnames[0]` | `sonarqube.k8s.harish2k01.xyz` |
| `ingress.enabled` | `False` |
| `ingress.hosts[0].name` | `sonarqube.your-org.com` |
| `initContainers.securityContext.allowPrivilegeEscalation` | `False` |
| `initContainers.securityContext.runAsNonRoot` | `True` |
| `initContainers.securityContext.runAsUser` | `1000` |
| `initContainers.securityContext.runAsGroup` | `0` |
| `initContainers.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `initContainers.securityContext.capabilities.drop[0]` | `ALL` |
| `initContainers.securityContext.readOnlyRootFilesystem` | `True` |
| `caCerts.enabled` | `False` |
| `initSysctl.enabled` | `False` |
| `initSysctl.securityContext.privileged` | `True` |
| `initSysctl.securityContext.runAsUser` | `0` |
| `initSysctl.securityContext.readOnlyRootFilesystem` | `True` |
| `initFs.enabled` | `True` |
| `initFs.securityContext.privileged` | `False` |
| `initFs.securityContext.runAsNonRoot` | `False` |
| `initFs.securityContext.runAsUser` | `0` |
| `initFs.securityContext.runAsGroup` | `0` |
| `initFs.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `initFs.securityContext.capabilities.drop[0]` | `ALL` |
| `initFs.securityContext.capabilities.add[0]` | `CHOWN` |
| `initFs.securityContext.readOnlyRootFilesystem` | `True` |
| `prometheusExporter.enabled` | `False` |
| `prometheusMonitoring.podMonitor.enabled` | `False` |
| `prometheusMonitoring.podMonitor.interval` | `30s` |
| `resources.limits.cpu` | `800m` |
| `resources.limits.memory` | `4Gi` |
| `resources.limits.ephemeral-storage` | `10Gi` |
| `resources.requests.cpu` | `400m` |
| `resources.requests.memory` | `2Gi` |
| `resources.requests.ephemeral-storage` | `2Gi` |
| `persistence.enabled` | `True` |
| `persistence.storageClass` | `longhorn` |
| `persistence.accessMode` | `ReadWriteOnce` |
| `persistence.size` | `2Gi` |
| `persistence.uid` | `1000` |
| `persistence.guid` | `0` |
| `jdbcOverwrite.enabled` | `True` |
| `tests.enabled` | `True` |
| `tests.resources.requests.cpu` | `500m` |
| `tests.resources.requests.memory` | `200M` |
| `tests.resources.requests.ephemeral-storage` | `100M` |
| `tests.resources.limits.cpu` | `500m` |
| `tests.resources.limits.memory` | `200M` |
| `tests.resources.limits.ephemeral-storage` | `1000M` |
| `mcp.enabled` | `False` |
| `mcp.image.repository` | `sonarsource/sonarqube-mcp` |
| `mcp.image.tag` | `1.22.0.3040` |
| `mcp.image.pullPolicy` | `IfNotPresent` |
| `mcp.port` | `8080` |
| `mcp.persistence.enabled` | `True` |
| `mcp.persistence.accessMode` | `ReadWriteOnce` |
| `mcp.persistence.size` | `1Gi` |
| `mcp.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `mcp.containerSecurityContext.runAsNonRoot` | `True` |
| `mcp.containerSecurityContext.runAsUser` | `1000` |
| `mcp.containerSecurityContext.runAsGroup` | `0` |
| `mcp.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `mcp.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `mcp.tls.enabled` | `False` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `OpenShift.enabled`
- `OpenShift.route.enabled`
- `caCerts.enabled`
- `ingress-nginx.enabled`
- `ingress.enabled`
- `initSysctl.enabled`
- `mcp.enabled`
- `mcp.tls.enabled`
- `networkPolicy.enabled`
- `prometheusExporter.enabled`
- `prometheusMonitoring.podMonitor.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `affinity`
- `ingress.annotations`
- `ingress.tls`
- `initContainers.resources`
- `mcp.resources`
- `nodeSelector`
- `tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| Cluster | `sonarqube-database` | CloudNativePG PostgreSQL cluster; instances: 1; storage: {'size': '2Gi', 'storageClass': 'longhorn'} | [manifests/sonarqube/database.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/sonarqube/database.yaml) |

## Operations

```sh
argocd app get sonarqube
argocd app diff sonarqube
kubectl -n sonarqube get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
