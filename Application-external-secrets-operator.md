# external-secrets-operator

Configured external-secret synchronization controller. The maintainer has identified this integration as not currently used.

**Use:** Configured; not currently used.  
**Namespace:** `external-secrets-operator`. **Argo CD project:** `default`.

Application definition: [argocd-apps/external-secrets-operator.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/external-secrets-operator.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://charts.external-secrets.io | `chart=external-secrets` | `2.8.0` | `external-secrets` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `external-secrets-operator` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/external-secrets-operator` | `main` | `external-secrets-operator` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`, `ServerSideApply=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/external-secrets-operator/values.yaml

[charts/external-secrets-operator/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/external-secrets-operator/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `bitwarden-sdk-server.enabled` | `False` |
| `image.repository` | `ghcr.io/external-secrets/external-secrets` |
| `image.pullPolicy` | `IfNotPresent` |
| `crds.conversion.enabled` | `False` |
| `genericTargets.enabled` | `False` |
| `podSecurityContext.enabled` | `True` |
| `securityContext.allowPrivilegeEscalation` | `False` |
| `securityContext.capabilities.drop[0]` | `ALL` |
| `securityContext.enabled` | `True` |
| `securityContext.readOnlyRootFilesystem` | `True` |
| `securityContext.runAsNonRoot` | `True` |
| `securityContext.runAsUser` | `1000` |
| `securityContext.seccompProfile.type` | `RuntimeDefault` |
| `resources.requests.cpu` | `10m` |
| `resources.requests.memory` | `32Mi` |
| `serviceMonitor.enabled` | `True` |
| `serviceMonitor.renderMode` | `alwaysRender` |
| `serviceMonitor.additionalLabels.release` | `kube-prometheus-stack` |
| `serviceMonitor.interval` | `30s` |
| `serviceMonitor.scrapeTimeout` | `25s` |
| `serviceMonitor.honorLabels` | `False` |
| `metrics.listen.port` | `8080` |
| `metrics.listen.auth.enabled` | `False` |
| `metrics.listen.secure.enabled` | `False` |
| `metrics.listen.secure.certDir` | `/etc/tls` |
| `metrics.listen.secure.certFile` | `/etc/tls/tls.crt` |
| `metrics.listen.secure.keyFile` | `/etc/tls/tls.key` |
| `metrics.service.enabled` | `False` |
| `metrics.service.port` | `8080` |
| `grafanaDashboard.enabled` | `False` |
| `livenessProbe.enabled` | `False` |
| `livenessProbe.spec.port` | `8082` |
| `livenessProbe.spec.httpGet.port` | `live` |
| `livenessProbe.spec.httpGet.path` | `/healthz` |
| `readinessProbe.enabled` | `False` |
| `readinessProbe.spec.httpGet.port` | `live` |
| `readinessProbe.spec.httpGet.path` | `/readyz` |
| `podDisruptionBudget.enabled` | `False` |
| `networkPolicy.enabled` | `False` |
| `networkPolicy.ingress[0].ports[0].port` | `8080` |
| `networkPolicy.ingress[0].ports[1].port` | `8082` |
| `webhook.replicaCount` | `1` |
| `webhook.networkPolicy.enabled` | `False` |
| `webhook.networkPolicy.ingress[0].ports[0].port` | `8080` |
| `webhook.networkPolicy.ingress[0].ports[1].port` | `8081` |
| `webhook.networkPolicy.ingress[0].ports[2].port` | `10250` |
| `webhook.image.repository` | `ghcr.io/external-secrets/external-secrets` |
| `webhook.image.pullPolicy` | `IfNotPresent` |
| `webhook.port` | `10250` |
| `webhook.certManager.enabled` | `False` |
| `webhook.podDisruptionBudget.enabled` | `False` |
| `webhook.metrics.listen.port` | `8080` |
| `webhook.metrics.listen.auth.enabled` | `False` |
| `webhook.metrics.listen.secure.enabled` | `False` |
| `webhook.metrics.listen.secure.certDir` | `/etc/tls` |
| `webhook.metrics.listen.secure.certFile` | `/etc/tls/tls.crt` |
| `webhook.metrics.listen.secure.keyFile` | `/etc/tls/tls.key` |
| `webhook.metrics.service.enabled` | `False` |
| `webhook.metrics.service.port` | `8080` |
| `webhook.livenessProbe.enabled` | `False` |
| `webhook.livenessProbe.port` | `8081` |
| `webhook.readinessProbe.enabled` | `True` |
| `webhook.readinessProbe.port` | `8081` |
| `webhook.startupProbe.enabled` | `False` |
| `webhook.podSecurityContext.enabled` | `True` |
| `webhook.securityContext.allowPrivilegeEscalation` | `False` |
| `webhook.securityContext.capabilities.drop[0]` | `ALL` |
| `webhook.securityContext.enabled` | `True` |
| `webhook.securityContext.readOnlyRootFilesystem` | `True` |
| `webhook.securityContext.runAsNonRoot` | `True` |
| `webhook.securityContext.runAsUser` | `1000` |
| `webhook.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `webhook.resources.requests.cpu` | `10m` |
| `webhook.resources.requests.memory` | `32Mi` |
| `webhook.service.enabled` | `True` |
| `webhook.service.type` | `ClusterIP` |
| `certController.replicaCount` | `1` |
| `certController.image.repository` | `ghcr.io/external-secrets/external-secrets` |
| `certController.image.pullPolicy` | `IfNotPresent` |
| `certController.networkPolicy.enabled` | `False` |
| `certController.networkPolicy.ingress[0].ports[0].port` | `8080` |
| `certController.networkPolicy.ingress[0].ports[1].port` | `8081` |
| `certController.podDisruptionBudget.enabled` | `False` |
| `certController.metrics.listen.port` | `8080` |
| `certController.metrics.listen.auth.enabled` | `False` |
| `certController.metrics.listen.secure.enabled` | `False` |
| `certController.metrics.listen.secure.certDir` | `/etc/tls` |
| `certController.metrics.listen.secure.certFile` | `/etc/tls/tls.crt` |
| `certController.metrics.listen.secure.keyFile` | `/etc/tls/tls.key` |
| `certController.metrics.service.enabled` | `False` |
| `certController.metrics.service.port` | `8080` |
| `certController.livenessProbe.enabled` | `False` |
| `certController.livenessProbe.port` | `8081` |
| `certController.readinessProbe.enabled` | `True` |
| `certController.readinessProbe.port` | `8081` |
| `certController.startupProbe.enabled` | `False` |
| `certController.podSecurityContext.enabled` | `True` |
| `certController.securityContext.allowPrivilegeEscalation` | `False` |
| `certController.securityContext.capabilities.drop[0]` | `ALL` |
| `certController.securityContext.enabled` | `True` |
| `certController.securityContext.readOnlyRootFilesystem` | `True` |
| `certController.securityContext.runAsNonRoot` | `True` |
| `certController.securityContext.runAsUser` | `1000` |
| `certController.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `certController.resources.requests.cpu` | `10m` |
| `certController.resources.requests.memory` | `32Mi` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `bitwarden-sdk-server.enabled`
- `certController.livenessProbe.enabled`
- `certController.metrics.listen.auth.enabled`
- `certController.metrics.listen.secure.enabled`
- `certController.metrics.service.enabled`
- `certController.networkPolicy.enabled`
- `certController.podDisruptionBudget.enabled`
- `certController.startupProbe.enabled`
- `crds.conversion.enabled`
- `genericTargets.enabled`
- `grafanaDashboard.enabled`
- `livenessProbe.enabled`
- `metrics.listen.auth.enabled`
- `metrics.listen.secure.enabled`
- `metrics.service.enabled`
- `networkPolicy.enabled`
- `podDisruptionBudget.enabled`
- `readinessProbe.enabled`
- `webhook.certManager.enabled`
- `webhook.livenessProbe.enabled`
- `webhook.metrics.listen.auth.enabled`
- `webhook.metrics.listen.secure.enabled`
- `webhook.metrics.service.enabled`
- `webhook.networkPolicy.enabled`
- `webhook.podDisruptionBudget.enabled`
- `webhook.startupProbe.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `affinity`
- `certController.affinity`
- `certController.nodeSelector`
- `certController.tolerations`
- `genericTargets.resources`
- `global.affinity`
- `global.nodeSelector`
- `global.tolerations`
- `nodeSelector`
- `tolerations`
- `webhook.affinity`
- `webhook.nodeSelector`
- `webhook.tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| ClusterSecretStore | `vault` | External secret provider declaration; configured but not currently used. | [manifests/external-secrets-operator/vault-clustersecretstore.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/external-secrets-operator/vault-clustersecretstore.yaml) |

## Operations

```sh
argocd app get external-secrets-operator
argocd app diff external-secrets-operator
kubectl -n external-secrets-operator get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
