# hashicorp-vault

Configured secret-management server. The maintainer has identified Vault and the associated External Secrets integration as not currently used.

**Use:** Configured; not currently used.  
**Namespace:** `hashicorp-vault`. **Argo CD project:** `default`.

Application definition: [argocd-apps/hashicorp-vault.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/hashicorp-vault.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://helm.releases.hashicorp.com | `chart=vault` | `0.34.0` | `vault` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `hashicorp-vault` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/hashicorp-vault` | `main` | `hashicorp-vault` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/hashicorp-vault/values.yaml

[charts/hashicorp-vault/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/hashicorp-vault/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `global.enabled` | `True` |
| `global.psp.enable` | `False` |
| `injector.enabled` | `False` |
| `injector.replicas` | `1` |
| `injector.port` | `8080` |
| `injector.leaderElector.enabled` | `True` |
| `injector.metrics.enabled` | `False` |
| `injector.image.repository` | `hashicorp/vault-k8s` |
| `injector.image.tag` | `1.7.5` |
| `injector.image.pullPolicy` | `IfNotPresent` |
| `injector.agentImage.repository` | `hashicorp/vault` |
| `injector.agentImage.tag` | `2.0.3` |
| `server.enabled` | `-` |
| `server.serviceCA.enabled` | `False` |
| `server.serviceCA.secretName` | `vault-tls` |
| `server.image.repository` | `hashicorp/vault` |
| `server.image.tag` | `2.0.3` |
| `server.image.pullPolicy` | `IfNotPresent` |
| `server.resources.requests.memory` | `256Mi` |
| `server.resources.requests.cpu` | `250m` |
| `server.resources.limits.memory` | `256Mi` |
| `server.resources.limits.cpu` | `250m` |
| `server.ingress.enabled` | `False` |
| `server.ingress.pathType` | `Prefix` |
| `server.ingress.activeService` | `True` |
| `server.ingress.hosts[0].host` | `chart-example.local` |
| `server.httproute.enabled` | `False` |
| `server.httproute.activeService` | `True` |
| `server.httproute.matches[0].path.type` | `PathPrefix` |
| `server.httproute.matches[0].path.value` | `/` |
| `server.route.enabled` | `False` |
| `server.route.host` | `chart-example.local` |
| `server.authDelegator.enabled` | `True` |
| `server.readinessProbe.enabled` | `True` |
| `server.readinessProbe.port` | `8200` |
| `server.livenessProbe.enabled` | `False` |
| `server.livenessProbe.path` | `/v1/sys/health?standbyok=true` |
| `server.livenessProbe.port` | `8200` |
| `server.networkPolicy.enabled` | `False` |
| `server.networkPolicy.ingress[0].ports[0].port` | `8200` |
| `server.networkPolicy.ingress[0].ports[1].port` | `8201` |
| `server.service.enabled` | `True` |
| `server.service.active.enabled` | `True` |
| `server.service.standby.enabled` | `True` |
| `server.service.instanceSelector.enabled` | `True` |
| `server.service.publishNotReadyAddresses` | `True` |
| `server.service.externalTrafficPolicy` | `Cluster` |
| `server.service.port` | `8200` |
| `server.service.targetPort` | `8200` |
| `server.dataStorage.enabled` | `True` |
| `server.dataStorage.size` | `2Gi` |
| `server.dataStorage.mountPath` | `/vault/data` |
| `server.auditStorage.enabled` | `False` |
| `server.auditStorage.size` | `10Gi` |
| `server.auditStorage.mountPath` | `/vault/audit` |
| `server.dev.enabled` | `False` |
| `server.standalone.enabled` | `-` |
| `server.ha.enabled` | `False` |
| `server.ha.replicas` | `3` |
| `server.ha.raft.enabled` | `False` |
| `server.ha.raft.redundancyZones.enabled` | `False` |
| `server.ha.disruptionBudget.enabled` | `True` |
| `server.serviceAccount.serviceDiscovery.enabled` | `True` |
| `ui.enabled` | `True` |
| `ui.targetPort` | `8200` |
| `csi.enabled` | `False` |
| `csi.image.repository` | `hashicorp/vault-csi-provider` |
| `csi.image.tag` | `1.7.3` |
| `csi.image.pullPolicy` | `IfNotPresent` |
| `csi.daemonSet.updateStrategy.type` | `RollingUpdate` |
| `csi.agent.enabled` | `True` |
| `csi.agent.image.repository` | `hashicorp/vault` |
| `csi.agent.image.tag` | `2.0.3` |
| `csi.agent.image.pullPolicy` | `IfNotPresent` |
| `csi.agent.securityContext.container.allowPrivilegeEscalation` | `False` |
| `csi.agent.securityContext.container.capabilities.drop[0]` | `ALL` |
| `csi.agent.securityContext.container.readOnlyRootFilesystem` | `True` |
| `csi.agent.securityContext.container.runAsNonRoot` | `True` |
| `csi.agent.securityContext.container.runAsUser` | `100` |
| `csi.agent.securityContext.container.runAsGroup` | `1000` |
| `serverTelemetry.serviceMonitor.enabled` | `True` |
| `serverTelemetry.serviceMonitor.selectors.release` | `kube-prometheus-stack` |
| `serverTelemetry.serviceMonitor.interval` | `30s` |
| `serverTelemetry.serviceMonitor.scrapeTimeout` | `10s` |
| `serverTelemetry.prometheusRules.enabled` | `False` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `csi.enabled`
- `injector.enabled`
- `injector.metrics.enabled`
- `server.auditStorage.enabled`
- `server.dev.enabled`
- `server.ha.enabled`
- `server.ha.raft.enabled`
- `server.ha.raft.redundancyZones.enabled`
- `server.httproute.enabled`
- `server.ingress.enabled`
- `server.livenessProbe.enabled`
- `server.networkPolicy.enabled`
- `server.route.enabled`
- `server.serviceCA.enabled`
- `serverTelemetry.prometheusRules.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `csi.agent.resources`
- `csi.pod.affinity`
- `csi.pod.nodeSelector`
- `csi.pod.tolerations`
- `csi.resources`
- `injector.nodeSelector`
- `injector.resources`
- `injector.tolerations`
- `server.ingress.annotations`
- `server.ingress.extraPaths`
- `server.ingress.hosts[0].paths`
- `server.ingress.ingressClassName`
- `server.ingress.labels`
- `server.ingress.tls`
- `server.networkPolicy.ingress[0].from[0].namespaceSelector`
- `server.nodeSelector`
- `server.tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| HTTPRoute | `hashicorp-vault` | Gateway: traefik/traefik-gateway; Backends: vault-ui:8200; Hosts: hashicorp-vault.k8s.harish2k01.xyz | [manifests/hashicorp-vault/hashicorp-vault-httproute.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/hashicorp-vault/hashicorp-vault-httproute.yaml) |

## Operations

```sh
argocd app get hashicorp-vault
argocd app diff hashicorp-vault
kubectl -n hashicorp-vault get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
