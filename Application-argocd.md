# argocd

Renders Git and Helm sources and reconciles Kubernetes Applications against their desired state.

**Use:** In use.  
**Namespace:** `argocd`. **Argo CD project:** `default`.

Application definition: [argocd-apps/argocd.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/argocd.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://argoproj.github.io/argo-helm | `chart=argo-cd` | `10.2.2` | `argocd` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `argocd` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/argocd` | `main` | `argocd` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/argocd/values.yaml

[charts/argocd/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/argocd/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `openshift.enabled` | `False` |
| `global.image.repository` | `quay.io/argoproj/argocd` |
| `global.image.imagePullPolicy` | `IfNotPresent` |
| `global.nodeSelector.kubernetes.io/os` | `linux` |
| `global.affinity.nodeAffinity.type` | `[sensitive payload or storage identifier omitted]` |
| `configs.cm.application.sync.impersonation.enabled` | `False` |
| `configs.cm.exec.enabled` | `False` |
| `configs.cm.admin.enabled` | `True` |
| `configs.cm.accounts.gitops-preview.enabled` | `true` |
| `configs.cm.accounts.gitops-pr-deployer.enabled` | `true` |
| `configs.cm.url` | `https://argocd.k8s.harish2k01.xyz` |
| `configs.cm.statusbadge.enabled` | `False` |
| `controller.replicas` | `1` |
| `controller.pdb.enabled` | `False` |
| `controller.vpa.enabled` | `False` |
| `controller.resources.limits.cpu` | `500m` |
| `controller.resources.limits.memory` | `1000Mi` |
| `controller.resources.requests.cpu` | `250m` |
| `controller.resources.requests.memory` | `500Mi` |
| `controller.containerSecurityContext.runAsNonRoot` | `True` |
| `controller.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `controller.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `controller.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `controller.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `controller.startupProbe.enabled` | `False` |
| `controller.metrics.enabled` | `True` |
| `controller.metrics.applicationLabels.enabled` | `False` |
| `controller.metrics.service.type` | `ClusterIP` |
| `controller.metrics.service.servicePort` | `8082` |
| `controller.metrics.service.portName` | `http-metrics` |
| `controller.metrics.serviceMonitor.enabled` | `True` |
| `controller.metrics.serviceMonitor.interval` | `30s` |
| `controller.metrics.serviceMonitor.honorLabels` | `False` |
| `controller.metrics.serviceMonitor.additionalLabels.release` | `kube-prometheus-stack` |
| `controller.metrics.rules.enabled` | `False` |
| `controller.clusterRoleRules.enabled` | `False` |
| `dex.enabled` | `False` |
| `dex.metrics.enabled` | `False` |
| `dex.metrics.service.portName` | `http-metrics` |
| `dex.metrics.serviceMonitor.enabled` | `False` |
| `dex.metrics.serviceMonitor.interval` | `30s` |
| `dex.metrics.serviceMonitor.honorLabels` | `False` |
| `dex.metrics.serviceMonitor.additionalLabels.release` | `kube-prometheus-stack` |
| `dex.pdb.enabled` | `False` |
| `dex.vpa.enabled` | `False` |
| `dex.image.repository` | `ghcr.io/dexidp/dex` |
| `dex.image.tag` | `v2.45.1` |
| `dex.initImage.resources.requests.cpu` | `5m` |
| `dex.initImage.resources.requests.memory` | `96Mi` |
| `dex.initImage.resources.limits.cpu` | `10m` |
| `dex.initImage.resources.limits.memory` | `144Mi` |
| `dex.certificateSecret.enabled` | `False` |
| `dex.resources.limits.cpu` | `50m` |
| `dex.resources.limits.memory` | `64Mi` |
| `dex.resources.requests.cpu` | `10m` |
| `dex.resources.requests.memory` | `32Mi` |
| `dex.containerSecurityContext.runAsNonRoot` | `True` |
| `dex.containerSecurityContext.runAsUser` | `1001` |
| `dex.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `dex.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `dex.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `dex.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `dex.livenessProbe.enabled` | `False` |
| `dex.readinessProbe.enabled` | `False` |
| `dex.startupProbe.enabled` | `False` |
| `redis.enabled` | `True` |
| `redis.pdb.enabled` | `False` |
| `redis.vpa.enabled` | `False` |
| `redis.image.repository` | `ecr-public.aws.com/docker/library/redis` |
| `redis.image.tag` | `8.2.3-alpine` |
| `redis.exporter.enabled` | `False` |
| `redis.exporter.image.repository` | `ghcr.io/oliver006/redis_exporter` |
| `redis.exporter.image.tag` | `v1.88.0` |
| `redis.exporter.containerSecurityContext.runAsNonRoot` | `True` |
| `redis.exporter.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `redis.exporter.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `redis.exporter.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `redis.exporter.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `redis.exporter.readinessProbe.enabled` | `False` |
| `redis.exporter.livenessProbe.enabled` | `False` |
| `redis.exporter.resources.limits.cpu` | `50m` |
| `redis.exporter.resources.limits.memory` | `64Mi` |
| `redis.exporter.resources.requests.cpu` | `10m` |
| `redis.exporter.resources.requests.memory` | `32Mi` |
| `redis.readinessProbe.enabled` | `False` |
| `redis.livenessProbe.enabled` | `False` |
| `redis.resources.limits.cpu` | `200m` |
| `redis.resources.limits.memory` | `128Mi` |
| `redis.resources.requests.cpu` | `100m` |
| `redis.resources.requests.memory` | `64Mi` |
| `redis.securityContext.runAsNonRoot` | `True` |
| `redis.securityContext.runAsUser` | `999` |
| `redis.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `redis.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `redis.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `redis.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `redis.metrics.enabled` | `False` |
| `redis.metrics.service.type` | `ClusterIP` |
| `redis.metrics.service.clusterIP` | `None` |
| `redis.metrics.service.servicePort` | `9121` |
| `redis.metrics.service.portName` | `http-metrics` |
| `redis.metrics.serviceMonitor.enabled` | `False` |
| `redis.metrics.serviceMonitor.interval` | `30s` |
| `redis.metrics.serviceMonitor.honorLabels` | `False` |
| `redis-ha.enabled` | `False` |
| `redis-ha.image.repository` | `ecr-public.aws.com/docker/library/redis` |
| `redis-ha.image.tag` | `8.2.3-alpine` |
| `redis-ha.exporter.enabled` | `False` |
| `redis-ha.persistentVolume.enabled` | `False` |
| `redis-ha.haproxy.enabled` | `True` |
| `redis-ha.haproxy.image.repository` | `ecr-public.aws.com/docker/library/haproxy` |
| `redis-ha.haproxy.metrics.enabled` | `True` |
| `redis-ha.haproxy.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `redis-ha.existingSecret` | `argocd-redis` |
| `redis-ha.topologySpreadConstraints.enabled` | `False` |
| `redis-ha.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `externalRedis.port` | `6379` |
| `redisSecretInit.enabled` | `True` |
| `redisSecretInit.resources.limits.cpu` | `200m` |
| `redisSecretInit.resources.limits.memory` | `128Mi` |
| `redisSecretInit.resources.requests.cpu` | `100m` |
| `redisSecretInit.resources.requests.memory` | `64Mi` |
| `redisSecretInit.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `redisSecretInit.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `redisSecretInit.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `redisSecretInit.containerSecurityContext.runAsNonRoot` | `True` |
| `redisSecretInit.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `server.replicas` | `1` |
| `server.autoscaling.enabled` | `False` |
| `server.pdb.enabled` | `False` |
| `server.vpa.enabled` | `False` |
| `server.extensions.enabled` | `False` |
| `server.extensions.image.repository` | `quay.io/argoprojlabs/argocd-extension-installer` |
| `server.extensions.image.tag` | `v1.0.1` |
| `server.extensions.containerSecurityContext.runAsNonRoot` | `True` |
| `server.extensions.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `server.extensions.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `server.extensions.containerSecurityContext.runAsUser` | `1000` |
| `server.extensions.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `server.extensions.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `server.extensions.resources.limits.cpu` | `75m` |
| `server.extensions.resources.limits.memory` | `256Mi` |
| `server.extensions.resources.requests.cpu` | `25m` |
| `server.extensions.resources.requests.memory` | `128Mi` |
| `server.resources.limits.cpu` | `100m` |
| `server.resources.limits.memory` | `128Mi` |
| `server.resources.requests.cpu` | `50m` |
| `server.resources.requests.memory` | `64Mi` |
| `server.containerSecurityContext.runAsNonRoot` | `True` |
| `server.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `server.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `server.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `server.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `server.readinessProbe.enabled` | `True` |
| `server.livenessProbe.enabled` | `True` |
| `server.startupProbe.enabled` | `False` |
| `server.certificate.enabled` | `False` |
| `server.certificate.privateKey.size` | `[credential value omitted]` |
| `server.certificateSecret.enabled` | `False` |
| `server.service.type` | `ClusterIP` |
| `server.service.nodePortHttp` | `30080` |
| `server.service.nodePortHttps` | `30443` |
| `server.service.servicePortHttp` | `80` |
| `server.service.servicePortHttps` | `443` |
| `server.service.servicePortHttpName` | `http` |
| `server.service.servicePortHttpsName` | `https` |
| `server.service.externalTrafficPolicy` | `Cluster` |
| `server.service.sessionAffinity` | `None` |
| `server.metrics.enabled` | `True` |
| `server.metrics.service.type` | `ClusterIP` |
| `server.metrics.service.servicePort` | `8083` |
| `server.metrics.service.portName` | `http-metrics` |
| `server.metrics.serviceMonitor.enabled` | `True` |
| `server.metrics.serviceMonitor.interval` | `30s` |
| `server.metrics.serviceMonitor.honorLabels` | `False` |
| `server.metrics.serviceMonitor.additionalLabels.release` | `kube-prometheus-stack` |
| `server.ingress.enabled` | `False` |
| `server.ingress.controller` | `generic` |
| `server.ingress.path` | `/` |
| `server.ingress.pathType` | `Prefix` |
| `server.ingress.tls` | `False` |
| `server.ingress.aws.backendProtocolVersion` | `GRPC` |
| `server.ingress.aws.serviceType` | `NodePort` |
| `server.ingress.gke.managedCertificate.create` | `True` |
| `server.ingressGrpc.enabled` | `False` |
| `server.ingressGrpc.path` | `/` |
| `server.route.enabled` | `False` |
| `server.httproute.enabled` | `False` |
| `server.httproute.rules[0].matches[0].path.type` | `PathPrefix` |
| `server.httproute.rules[0].matches[0].path.value` | `/` |
| `server.grpcroute.enabled` | `False` |
| `server.grpcroute.rules[0].matches[0].method.type` | `Exact` |
| `server.backendTLSPolicy.enabled` | `False` |
| `server.listenerset.enabled` | `False` |
| `server.listenerset.port` | `443` |
| `server.listenerset.tls.enabled` | `True` |
| `server.clusterRoleRules.enabled` | `False` |
| `repoServer.replicas` | `1` |
| `repoServer.autoscaling.enabled` | `False` |
| `repoServer.pdb.enabled` | `False` |
| `repoServer.vpa.enabled` | `False` |
| `repoServer.copyutil.resources.limits.cpu` | `100m` |
| `repoServer.copyutil.resources.limits.memory` | `128Mi` |
| `repoServer.copyutil.resources.requests.cpu` | `50m` |
| `repoServer.copyutil.resources.requests.memory` | `64Mi` |
| `repoServer.resources.limits.cpu` | `500m` |
| `repoServer.resources.limits.memory` | `1000Mi` |
| `repoServer.resources.requests.cpu` | `250m` |
| `repoServer.resources.requests.memory` | `500Mi` |
| `repoServer.containerSecurityContext.runAsNonRoot` | `True` |
| `repoServer.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `repoServer.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `repoServer.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `repoServer.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `repoServer.readinessProbe.enabled` | `True` |
| `repoServer.livenessProbe.enabled` | `True` |
| `repoServer.startupProbe.enabled` | `False` |
| `repoServer.certificateSecret.enabled` | `False` |
| `repoServer.service.port` | `8081` |
| `repoServer.service.portName` | `tcp-repo-server` |
| `repoServer.metrics.enabled` | `True` |
| `repoServer.metrics.service.type` | `ClusterIP` |
| `repoServer.metrics.service.servicePort` | `8084` |
| `repoServer.metrics.service.portName` | `http-metrics` |
| `repoServer.metrics.serviceMonitor.enabled` | `True` |
| `repoServer.metrics.serviceMonitor.interval` | `30s` |
| `repoServer.metrics.serviceMonitor.honorLabels` | `False` |
| `repoServer.metrics.serviceMonitor.additionalLabels.release` | `kube-prometheus-stack` |
| `repoServer.clusterRoleRules.enabled` | `False` |
| `applicationSet.replicas` | `1` |
| `applicationSet.pdb.enabled` | `False` |
| `applicationSet.vpa.enabled` | `False` |
| `applicationSet.metrics.enabled` | `True` |
| `applicationSet.metrics.service.type` | `ClusterIP` |
| `applicationSet.metrics.service.servicePort` | `8080` |
| `applicationSet.metrics.service.portName` | `http-metrics` |
| `applicationSet.metrics.serviceMonitor.enabled` | `True` |
| `applicationSet.metrics.serviceMonitor.interval` | `30s` |
| `applicationSet.metrics.serviceMonitor.honorLabels` | `False` |
| `applicationSet.metrics.serviceMonitor.additionalLabels.release` | `kube-prometheus-stack` |
| `applicationSet.service.type` | `ClusterIP` |
| `applicationSet.service.port` | `7000` |
| `applicationSet.service.portName` | `http-webhook` |
| `applicationSet.resources.limits.cpu` | `100m` |
| `applicationSet.resources.limits.memory` | `128Mi` |
| `applicationSet.resources.requests.cpu` | `100m` |
| `applicationSet.resources.requests.memory` | `128Mi` |
| `applicationSet.containerSecurityContext.runAsNonRoot` | `True` |
| `applicationSet.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `applicationSet.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `applicationSet.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `applicationSet.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `applicationSet.readinessProbe.enabled` | `False` |
| `applicationSet.livenessProbe.enabled` | `False` |
| `applicationSet.startupProbe.enabled` | `False` |
| `applicationSet.certificate.enabled` | `False` |
| `applicationSet.certificate.privateKey.size` | `[credential value omitted]` |
| `applicationSet.ingress.enabled` | `False` |
| `applicationSet.ingress.path` | `/api/webhook` |
| `applicationSet.ingress.pathType` | `Prefix` |
| `applicationSet.ingress.tls` | `False` |
| `applicationSet.httproute.enabled` | `False` |
| `applicationSet.httproute.rules[0].matches[0].path.type` | `PathPrefix` |
| `applicationSet.httproute.rules[0].matches[0].path.value` | `/api/webhook` |
| `applicationSet.listenerset.enabled` | `False` |
| `applicationSet.listenerset.port` | `443` |
| `applicationSet.listenerset.tls.enabled` | `True` |
| `notifications.enabled` | `True` |
| `notifications.pdb.enabled` | `False` |
| `notifications.vpa.enabled` | `False` |
| `notifications.metrics.enabled` | `True` |
| `notifications.metrics.port` | `9001` |
| `notifications.metrics.service.type` | `ClusterIP` |
| `notifications.metrics.service.portName` | `http-metrics` |
| `notifications.metrics.serviceMonitor.enabled` | `True` |
| `notifications.metrics.serviceMonitor.additionalLabels.release` | `kube-prometheus-stack` |
| `notifications.metrics.serviceMonitor.honorLabels` | `False` |
| `notifications.resources.limits.cpu` | `100m` |
| `notifications.resources.limits.memory` | `128Mi` |
| `notifications.resources.requests.cpu` | `100m` |
| `notifications.resources.requests.memory` | `128Mi` |
| `notifications.containerSecurityContext.runAsNonRoot` | `True` |
| `notifications.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `notifications.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `notifications.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `notifications.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `notifications.readinessProbe.enabled` | `False` |
| `notifications.livenessProbe.enabled` | `False` |
| `notifications.startupProbe.enabled` | `False` |
| `notifications.deploymentStrategy.type` | `Recreate` |
| `commitServer.enabled` | `False` |
| `commitServer.metrics.enabled` | `False` |
| `commitServer.metrics.service.type` | `ClusterIP` |
| `commitServer.metrics.service.servicePort` | `8087` |
| `commitServer.metrics.service.portName` | `metrics` |
| `commitServer.service.port` | `8086` |
| `commitServer.service.portName` | `server` |
| `commitServer.resources.limits.cpu` | `100m` |
| `commitServer.resources.limits.memory` | `128Mi` |
| `commitServer.resources.requests.cpu` | `100m` |
| `commitServer.resources.requests.memory` | `128Mi` |
| `commitServer.containerSecurityContext.runAsNonRoot` | `True` |
| `commitServer.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `commitServer.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `commitServer.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `commitServer.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `commitServer.readinessProbe.enabled` | `True` |
| `commitServer.livenessProbe.enabled` | `True` |
| `commitServer.startupProbe.enabled` | `False` |
| `commitServer.vpa.enabled` | `False` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `applicationSet.certificate.enabled`
- `applicationSet.httproute.enabled`
- `applicationSet.ingress.enabled`
- `applicationSet.listenerset.enabled`
- `applicationSet.livenessProbe.enabled`
- `applicationSet.pdb.enabled`
- `applicationSet.readinessProbe.enabled`
- `applicationSet.startupProbe.enabled`
- `applicationSet.vpa.enabled`
- `commitServer.enabled`
- `commitServer.metrics.enabled`
- `commitServer.startupProbe.enabled`
- `commitServer.vpa.enabled`
- `configs.cm.application.sync.impersonation.enabled`
- `configs.cm.exec.enabled`
- `configs.cm.statusbadge.enabled`
- `controller.clusterRoleRules.enabled`
- `controller.metrics.applicationLabels.enabled`
- `controller.metrics.rules.enabled`
- `controller.pdb.enabled`
- `controller.startupProbe.enabled`
- `controller.vpa.enabled`
- `dex.certificateSecret.enabled`
- `dex.enabled`
- `dex.livenessProbe.enabled`
- `dex.metrics.enabled`
- `dex.metrics.serviceMonitor.enabled`
- `dex.pdb.enabled`
- `dex.readinessProbe.enabled`
- `dex.startupProbe.enabled`
- `dex.vpa.enabled`
- `notifications.livenessProbe.enabled`
- `notifications.pdb.enabled`
- `notifications.readinessProbe.enabled`
- `notifications.startupProbe.enabled`
- `notifications.vpa.enabled`
- `openshift.enabled`
- `redis-ha.enabled`
- `redis-ha.exporter.enabled`
- `redis-ha.persistentVolume.enabled`
- `redis-ha.topologySpreadConstraints.enabled`
- `redis.exporter.enabled`
- `redis.exporter.livenessProbe.enabled`
- `redis.exporter.readinessProbe.enabled`
- `redis.livenessProbe.enabled`
- `redis.metrics.enabled`
- `redis.metrics.serviceMonitor.enabled`
- `redis.pdb.enabled`
- `redis.readinessProbe.enabled`
- `redis.vpa.enabled`
- `repoServer.autoscaling.enabled`
- `repoServer.certificateSecret.enabled`
- `repoServer.clusterRoleRules.enabled`
- `repoServer.pdb.enabled`
- `repoServer.startupProbe.enabled`
- `repoServer.vpa.enabled`
- `server.autoscaling.enabled`
- `server.backendTLSPolicy.enabled`
- `server.certificate.enabled`
- `server.certificateSecret.enabled`
- `server.clusterRoleRules.enabled`
- `server.extensions.enabled`
- `server.grpcroute.enabled`
- `server.httproute.enabled`
- `server.ingress.enabled`
- `server.ingressGrpc.enabled`
- `server.listenerset.enabled`
- `server.pdb.enabled`
- `server.route.enabled`
- `server.startupProbe.enabled`
- `server.vpa.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `applicationSet.affinity`
- `applicationSet.ingress.annotations`
- `applicationSet.ingress.extraHosts`
- `applicationSet.ingress.extraPaths`
- `applicationSet.ingress.extraRules`
- `applicationSet.ingress.extraTls`
- `applicationSet.ingress.hostname`
- `applicationSet.ingress.ingressClassName`
- `applicationSet.ingress.labels`
- `applicationSet.nodeSelector`
- `applicationSet.tolerations`
- `commitServer.affinity`
- `commitServer.nodeSelector`
- `commitServer.tolerations`
- `controller.affinity`
- `controller.nodeSelector`
- `controller.tolerations`
- `dex.affinity`
- `dex.nodeSelector`
- `dex.tolerations`
- `externalRedis.existingSecret`
- `global.affinity.nodeAffinity.matchExpressions`
- `global.tolerations`
- `notifications.affinity`
- `notifications.nodeSelector`
- `notifications.tolerations`
- `redis-ha.affinity`
- `redis-ha.haproxy.affinity`
- `redis-ha.haproxy.tolerations`
- `redis-ha.tolerations`
- `redis.affinity`
- `redis.nodeSelector`
- `redis.tolerations`
- `redisSecretInit.affinity`
- `redisSecretInit.nodeSelector`
- `redisSecretInit.tolerations`
- `repoServer.affinity`
- `repoServer.autoscaling.behavior`
- `repoServer.autoscaling.metrics`
- `repoServer.existingVolumes`
- `repoServer.nodeSelector`
- `repoServer.tolerations`
- `server.affinity`
- `server.autoscaling.behavior`
- `server.autoscaling.metrics`
- `server.ingress.annotations`
- `server.ingress.aws.serviceAnnotations`
- `server.ingress.extraHosts`
- `server.ingress.extraPaths`
- `server.ingress.extraRules`
- `server.ingress.extraTls`
- `server.ingress.gke.backendConfig`
- `server.ingress.gke.frontendConfig`
- `server.ingress.gke.managedCertificate.extraDomains`
- `server.ingress.hostname`
- `server.ingress.ingressClassName`
- `server.ingress.labels`
- `server.ingressGrpc.annotations`
- `server.ingressGrpc.extraHosts`
- `server.ingressGrpc.extraPaths`
- `server.ingressGrpc.extraRules`
- `server.ingressGrpc.extraTls`
- `server.ingressGrpc.hostname`
- `server.ingressGrpc.ingressClassName`
- `server.ingressGrpc.labels`
- `server.nodeSelector`
- `server.tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| HTTPRoute | `argocd-server` | Gateway: traefik/traefik-gateway; Backends: argocd-server:80; Hosts: argocd.k8s.harish2k01.xyz | [manifests/argocd/argocd-httproute.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/argocd/argocd-httproute.yaml) |

## Operations

```sh
argocd app get argocd
argocd app diff argocd
kubectl -n argocd get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
