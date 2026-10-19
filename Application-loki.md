# loki

Log storage and querying backend in the monitoring namespace; collectors and Grafana use its service endpoints.

**Use:** In use.  
**Namespace:** `monitoring`. **Argo CD project:** `default`.

Application definition: [argocd-apps/loki.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/loki.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://grafana-community.github.io/helm-charts | `chart=loki` | `18.7.1` | `loki` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `loki` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/loki/values.yaml

[charts/loki/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/loki/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `deploymentMode` | `Monolithic` |
| `defaults.kedaAutoscaling.authentication.enabled` | `False` |
| `defaults.statefulSetRecreateJob.image.registry` | `registry.k8s.io` |
| `defaults.statefulSetRecreateJob.image.repository` | `kubectl` |
| `loki.livenessProbe.httpGet.path` | `/loki/api/v1/status/buildinfo` |
| `loki.livenessProbe.httpGet.port` | `http-metrics` |
| `loki.readinessProbe.httpGet.path` | `/ready` |
| `loki.readinessProbe.httpGet.port` | `http-metrics` |
| `loki.image.registry` | `docker.io` |
| `loki.image.repository` | `grafana/loki` |
| `loki.image.pullPolicy` | `IfNotPresent` |
| `loki.podSecurityContext.fsGroup` | `10001` |
| `loki.podSecurityContext.fsGroupChangePolicy` | `OnRootMismatch` |
| `loki.podSecurityContext.runAsGroup` | `10001` |
| `loki.podSecurityContext.runAsNonRoot` | `True` |
| `loki.podSecurityContext.runAsUser` | `10001` |
| `loki.podSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `loki.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `loki.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `loki.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `loki.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `loki.storage.type` | `filesystem` |
| `loki.storage.object_store.type` | `s3` |
| `loki.pattern_ingester.enabled` | `True` |
| `loki.ui.enabled` | `False` |
| `loki.ui.gateway.enabled` | `True` |
| `loki.tracing.enabled` | `False` |
| `loki.bloom_build.enabled` | `False` |
| `loki.bloom_gateway.enabled` | `False` |
| `test.enabled` | `False` |
| `test.image.registry` | `docker.io` |
| `test.image.repository` | `grafana/loki-helm-test` |
| `test.image.tag` | `latest` |
| `test.image.pullPolicy` | `IfNotPresent` |
| `lokiCanary.enabled` | `False` |
| `lokiCanary.podDisruptionBudget.enabled` | `True` |
| `lokiCanary.podSecurityContext.fsGroup` | `10001` |
| `lokiCanary.podSecurityContext.fsGroupChangePolicy` | `OnRootMismatch` |
| `lokiCanary.podSecurityContext.runAsGroup` | `10001` |
| `lokiCanary.podSecurityContext.runAsNonRoot` | `True` |
| `lokiCanary.podSecurityContext.runAsUser` | `10001` |
| `lokiCanary.podSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `lokiCanary.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `lokiCanary.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `lokiCanary.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `lokiCanary.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `lokiCanary.image.registry` | `docker.io` |
| `lokiCanary.image.repository` | `grafana/loki-canary` |
| `lokiCanary.image.pullPolicy` | `IfNotPresent` |
| `lokiCanary.livenessProbe.httpGet.path` | `/metrics` |
| `lokiCanary.livenessProbe.httpGet.port` | `http-metrics` |
| `lokiCanary.readinessProbe.httpGet.path` | `/metrics` |
| `lokiCanary.readinessProbe.httpGet.port` | `http-metrics` |
| `lokiCanary.updateStrategy.type` | `RollingUpdate` |
| `lokiCanary.replicas` | `1` |
| `networkPolicy.enabled` | `False` |
| `networkPolicy.alertmanager.port` | `9093` |
| `memberlist.service.publishNotReadyAddresses` | `False` |
| `gateway.enabled` | `False` |
| `gateway.replicas` | `1` |
| `gateway.containerPort` | `8080` |
| `gateway.autoscaling.enabled` | `False` |
| `gateway.kedaAutoscaling.enabled` | `False` |
| `gateway.deploymentStrategy.type` | `RollingUpdate` |
| `gateway.image.registry` | `docker.io` |
| `gateway.image.repository` | `nginxinc/nginx-unprivileged` |
| `gateway.image.tag` | `1.31-alpine` |
| `gateway.image.pullPolicy` | `IfNotPresent` |
| `gateway.podSecurityContext.fsGroup` | `101` |
| `gateway.podSecurityContext.runAsGroup` | `101` |
| `gateway.podSecurityContext.runAsNonRoot` | `True` |
| `gateway.podSecurityContext.runAsUser` | `101` |
| `gateway.podSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `gateway.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `gateway.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `gateway.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `gateway.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `gateway.podDisruptionBudget.enabled` | `True` |
| `gateway.service.port` | `80` |
| `gateway.service.type` | `ClusterIP` |
| `gateway.ingress.enabled` | `False` |
| `gateway.ingress.hosts[0].host` | `gateway.loki.example.com` |
| `gateway.ingress.hosts[0].paths[0].path` | `/` |
| `gateway.ingress.tls[0].secretName` | `loki-gateway-tls` |
| `gateway.ingress.tls[0].hosts[0]` | `gateway.loki.example.com` |
| `gateway.basicAuth.enabled` | `False` |
| `gateway.route.main.enabled` | `False` |
| `gateway.route.main.matches[0].path.type` | `PathPrefix` |
| `gateway.readinessProbe.httpGet.path` | `/` |
| `gateway.readinessProbe.httpGet.port` | `http` |
| `gateway.metrics.enabled` | `True` |
| `gateway.metrics.image.registry` | `ghcr.io` |
| `gateway.metrics.image.repository` | `jkroepke/access-log-exporter` |
| `gateway.metrics.image.tag` | `0.4.9` |
| `gateway.metrics.image.pullPolicy` | `IfNotPresent` |
| `gateway.metrics.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `gateway.metrics.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `gateway.metrics.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `gateway.metrics.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `gateway.metrics.containerSecurityContext.privileged` | `False` |
| `gateway.metrics.containerSecurityContext.runAsNonRoot` | `True` |
| `gateway.metrics.containerSecurityContext.runAsUser` | `65532` |
| `gateway.metrics.containerSecurityContext.runAsGroup` | `65532` |
| `gateway.metrics.livenessProbe.httpGet.path` | `/health` |
| `gateway.metrics.livenessProbe.httpGet.port` | `http-metrics` |
| `gateway.metrics.livenessProbe.initialDelaySeconds` | `30` |
| `gateway.metrics.livenessProbe.periodSeconds` | `10` |
| `gateway.metrics.livenessProbe.timeoutSeconds` | `5` |
| `gateway.metrics.livenessProbe.failureThreshold` | `3` |
| `gateway.metrics.readinessProbe.httpGet.path` | `/health` |
| `gateway.metrics.readinessProbe.httpGet.port` | `http-metrics` |
| `gateway.metrics.readinessProbe.initialDelaySeconds` | `5` |
| `gateway.metrics.readinessProbe.periodSeconds` | `5` |
| `gateway.metrics.readinessProbe.timeoutSeconds` | `3` |
| `gateway.metrics.readinessProbe.failureThreshold` | `3` |
| `ingress.enabled` | `False` |
| `ingress.paths.distributor[0]` | `/api/prom/push` |
| `ingress.paths.distributor[1]` | `/loki/api/v1/push` |
| `ingress.paths.distributor[2]` | `/otlp/v1/logs` |
| `ingress.paths.queryFrontend[0]` | `/api/prom/query` |
| `ingress.paths.queryFrontend[1]` | `/api/prom/label` |
| `ingress.paths.queryFrontend[2]` | `/api/prom/series` |
| `ingress.paths.queryFrontend[3]` | `/api/prom/tail` |
| `ingress.paths.queryFrontend[4]` | `/loki/api/v1/query` |
| `ingress.paths.queryFrontend[5]` | `/loki/api/v1/query_range` |
| `ingress.paths.queryFrontend[6]` | `/loki/api/v1/tail` |
| `ingress.paths.queryFrontend[7]` | `/loki/api/v1/label` |
| `ingress.paths.queryFrontend[8]` | `/loki/api/v1/labels` |
| `ingress.paths.queryFrontend[9]` | `/loki/api/v1/series` |
| `ingress.paths.queryFrontend[10]` | `/loki/api/v1/index/stats` |
| `ingress.paths.queryFrontend[11]` | `/loki/api/v1/index/volume` |
| `ingress.paths.queryFrontend[12]` | `/loki/api/v1/index/volume_range` |
| `ingress.paths.queryFrontend[13]` | `/loki/api/v1/format_query` |
| `ingress.paths.queryFrontend[14]` | `/loki/api/v1/detected_field` |
| `ingress.paths.queryFrontend[15]` | `/loki/api/v1/detected_fields` |
| `ingress.paths.queryFrontend[16]` | `/loki/api/v1/detected_labels` |
| `ingress.paths.queryFrontend[17]` | `/loki/api/v1/patterns` |
| `ingress.paths.queryFrontend[18]` | `/ui` |
| `ingress.paths.ruler[0]` | `/api/prom/rules` |
| `ingress.paths.ruler[1]` | `/api/prom/api/v1/rules` |
| `ingress.paths.ruler[2]` | `/api/prom/api/v1/alerts` |
| `ingress.paths.ruler[3]` | `/loki/api/v1/rules` |
| `ingress.paths.ruler[4]` | `/prometheus/api/v1/rules` |
| `ingress.paths.ruler[5]` | `/prometheus/api/v1/alerts` |
| `ingress.paths.compactor[0]` | `/loki/api/v1/delete` |
| `ingress.hosts[0]` | `loki.example.com` |
| `route.main.enabled` | `False` |
| `migrate.fromDistributed.enabled` | `False` |
| `podDisruptionBudget.enabled` | `False` |
| `singleBinary.enabled` | `True` |
| `singleBinary.replicas` | `1` |
| `singleBinary.statefulSetRecreateJob.enabled` | `False` |
| `singleBinary.autoscaling.enabled` | `False` |
| `singleBinary.autoscaling.behavior.enabled` | `False` |
| `singleBinary.kedaAutoscaling.enabled` | `False` |
| `singleBinary.podDisruptionBudget.enabled` | `True` |
| `singleBinary.service.type` | `ClusterIP` |
| `singleBinary.persistence.whenScaled` | `Delete` |
| `singleBinary.persistence.whenDeleted` | `Delete` |
| `singleBinary.persistence.enableStatefulSetAutoDeletePVC` | `False` |
| `singleBinary.persistence.enabled` | `True` |
| `singleBinary.persistence.accessModes[0]` | `ReadWriteOnce` |
| `singleBinary.persistence.size` | `5Gi` |
| `singleBinary.persistence.storageClass` | `longhorn` |
| `write.enabled` | `False` |
| `write.statefulSetRecreateJob.enabled` | `False` |
| `write.replicas` | `0` |
| `write.autoscaling.enabled` | `False` |
| `write.autoscaling.behavior.scaleUp.policies[0].type` | `Pods` |
| `write.autoscaling.behavior.scaleDown.policies[0].type` | `Pods` |
| `write.kedaAutoscaling.enabled` | `False` |
| `write.service.type` | `ClusterIP` |
| `write.podDisruptionBudget.enabled` | `True` |
| `write.persistence.volumeClaimsEnabled` | `True` |
| `write.persistence.accessModes[0]` | `ReadWriteOnce` |
| `write.persistence.enableStatefulSetAutoDeletePVC` | `False` |
| `write.persistence.size` | `10Gi` |
| `read.enabled` | `False` |
| `read.replicas` | `0` |
| `read.autoscaling.enabled` | `False` |
| `read.kedaAutoscaling.enabled` | `False` |
| `read.service.type` | `ClusterIP` |
| `read.podDisruptionBudget.enabled` | `True` |
| `backend.enabled` | `False` |
| `backend.statefulSetRecreateJob.enabled` | `False` |
| `backend.replicas` | `0` |
| `backend.autoscaling.enabled` | `False` |
| `backend.kedaAutoscaling.enabled` | `False` |
| `backend.service.type` | `ClusterIP` |
| `backend.podDisruptionBudget.enabled` | `True` |
| `backend.persistence.enabled` | `False` |
| `backend.persistence.volumeClaimsEnabled` | `True` |
| `backend.persistence.accessModes[0]` | `ReadWriteOnce` |
| `backend.persistence.whenScaled` | `Delete` |
| `backend.persistence.whenDeleted` | `Delete` |
| `backend.persistence.enableStatefulSetAutoDeletePVC` | `True` |
| `backend.persistence.size` | `10Gi` |
| `ingester.enabled` | `False` |
| `ingester.statefulSetRecreateJob.enabled` | `False` |
| `ingester.strategy.type` | `RollingUpdate` |
| `ingester.replicas` | `0` |
| `ingester.autoscaling.enabled` | `False` |
| `ingester.autoscaling.behavior.enabled` | `False` |
| `ingester.kedaAutoscaling.enabled` | `False` |
| `ingester.service.type` | `ClusterIP` |
| `ingester.podDisruptionBudget.enabled` | `True` |
| `ingester.updateStrategy.type` | `RollingUpdate` |
| `ingester.persistence.enabled` | `False` |
| `ingester.persistence.inMemory` | `False` |
| `ingester.persistence.claims[0].name` | `data` |
| `ingester.persistence.claims[0].accessModes[0]` | `ReadWriteOnce` |
| `ingester.persistence.claims[0].size` | `10Gi` |
| `ingester.persistence.enableStatefulSetAutoDeletePVC` | `False` |
| `ingester.persistence.whenDeleted` | `Retain` |
| `ingester.persistence.whenScaled` | `Retain` |
| `ingester.zoneAwareReplication.enabled` | `True` |
| `ingester.zoneAwareReplication.migration.enabled` | `False` |
| `distributor.enabled` | `False` |
| `distributor.replicas` | `0` |
| `distributor.autoscaling.enabled` | `False` |
| `distributor.autoscaling.behavior.enabled` | `False` |
| `distributor.kedaAutoscaling.enabled` | `False` |
| `distributor.service.type` | `ClusterIP` |
| `distributor.podDisruptionBudget.enabled` | `True` |
| `querier.enabled` | `False` |
| `querier.replicas` | `0` |
| `querier.strategy.type` | `RollingUpdate` |
| `querier.autoscaling.enabled` | `False` |
| `querier.autoscaling.behavior.enabled` | `False` |
| `querier.kedaAutoscaling.enabled` | `False` |
| `querier.kedaAutoscaling.triggers[0].type` | `prometheus` |
| `querier.service.type` | `ClusterIP` |
| `querier.podDisruptionBudget.enabled` | `True` |
| `queryFrontend.enabled` | `False` |
| `queryFrontend.replicas` | `0` |
| `queryFrontend.strategy.type` | `RollingUpdate` |
| `queryFrontend.autoscaling.enabled` | `False` |
| `queryFrontend.autoscaling.behavior.enabled` | `False` |
| `queryFrontend.kedaAutoscaling.enabled` | `False` |
| `queryFrontend.service.type` | `ClusterIP` |
| `queryFrontend.podDisruptionBudget.enabled` | `True` |
| `queryFrontend.loadBalancer.enabled` | `True` |
| `queryScheduler.enabled` | `False` |
| `queryScheduler.replicas` | `0` |
| `queryScheduler.strategy.type` | `RollingUpdate` |
| `queryScheduler.service.type` | `ClusterIP` |
| `queryScheduler.podDisruptionBudget.enabled` | `True` |
| `indexGateway.enabled` | `False` |
| `indexGateway.statefulSetRecreateJob.enabled` | `False` |
| `indexGateway.replicas` | `0` |
| `indexGateway.service.type` | `ClusterIP` |
| `indexGateway.podDisruptionBudget.enabled` | `True` |
| `indexGateway.persistence.enabled` | `False` |
| `indexGateway.persistence.accessModes[0]` | `ReadWriteOnce` |
| `indexGateway.persistence.size` | `10Gi` |
| `indexGateway.persistence.enableStatefulSetAutoDeletePVC` | `False` |
| `indexGateway.persistence.whenDeleted` | `Retain` |
| `indexGateway.persistence.whenScaled` | `Retain` |
| `indexGateway.strategy.type` | `RollingUpdate` |
| `compactor.enabled` | `False` |
| `compactor.statefulSetRecreateJob.enabled` | `False` |
| `compactor.replicas` | `0` |
| `compactor.service.type` | `ClusterIP` |
| `compactor.persistence.enabled` | `False` |
| `compactor.persistence.type` | `pvc` |
| `compactor.persistence.accessModes[0]` | `ReadWriteOnce` |
| `compactor.persistence.size` | `10Gi` |
| `compactor.persistence.claims[0].name` | `data` |
| `compactor.persistence.claims[0].accessModes[0]` | `ReadWriteOnce` |
| `compactor.persistence.claims[0].size` | `10Gi` |
| `compactor.persistence.enableStatefulSetAutoDeletePVC` | `False` |
| `compactor.persistence.whenDeleted` | `Retain` |
| `compactor.persistence.whenScaled` | `Retain` |
| `bloomGateway.enabled` | `False` |
| `bloomGateway.statefulSetRecreateJob.enabled` | `False` |
| `bloomGateway.replicas` | `0` |
| `bloomGateway.service.type` | `ClusterIP` |
| `bloomGateway.podDisruptionBudget.enabled` | `True` |
| `bloomGateway.persistence.enabled` | `False` |
| `bloomGateway.persistence.claims[0].name` | `data` |
| `bloomGateway.persistence.claims[0].accessModes[0]` | `ReadWriteOnce` |
| `bloomGateway.persistence.claims[0].size` | `10Gi` |
| `bloomGateway.persistence.enableStatefulSetAutoDeletePVC` | `False` |
| `bloomGateway.persistence.whenDeleted` | `Retain` |
| `bloomGateway.persistence.whenScaled` | `Retain` |
| `bloomPlanner.enabled` | `False` |
| `bloomPlanner.statefulSetRecreateJob.enabled` | `False` |
| `bloomPlanner.replicas` | `0` |
| `bloomPlanner.service.type` | `ClusterIP` |
| `bloomPlanner.podDisruptionBudget.enabled` | `True` |
| `bloomPlanner.persistence.enabled` | `False` |
| `bloomPlanner.persistence.claims[0].name` | `data` |
| `bloomPlanner.persistence.claims[0].accessModes[0]` | `ReadWriteOnce` |
| `bloomPlanner.persistence.claims[0].size` | `10Gi` |
| `bloomPlanner.persistence.enableStatefulSetAutoDeletePVC` | `False` |
| `bloomPlanner.persistence.whenDeleted` | `Retain` |
| `bloomPlanner.persistence.whenScaled` | `Retain` |
| `bloomBuilder.enabled` | `False` |
| `bloomBuilder.statefulSetRecreateJob.enabled` | `False` |
| `bloomBuilder.replicas` | `0` |
| `bloomBuilder.autoscaling.enabled` | `False` |
| `bloomBuilder.autoscaling.behavior.enabled` | `False` |
| `bloomBuilder.kedaAutoscaling.enabled` | `False` |
| `bloomBuilder.service.type` | `ClusterIP` |
| `bloomBuilder.podDisruptionBudget.enabled` | `True` |
| `bloomBuilder.persistence.enabled` | `False` |
| `bloomBuilder.persistence.type` | `ephemeral` |
| `bloomBuilder.persistence.accessModes[0]` | `ReadWriteOnce` |
| `bloomBuilder.persistence.size` | `10Gi` |
| `patternIngester.enabled` | `False` |
| `patternIngester.statefulSetRecreateJob.enabled` | `False` |
| `patternIngester.replicas` | `0` |
| `patternIngester.podDisruptionBudget.enabled` | `True` |
| `patternIngester.persistence.enabled` | `False` |
| `patternIngester.persistence.size` | `10Gi` |
| `patternIngester.persistence.claims[0].name` | `data` |
| `patternIngester.persistence.claims[0].accessModes[0]` | `ReadWriteOnce` |
| `patternIngester.persistence.claims[0].size` | `10Gi` |
| `patternIngester.persistence.enableStatefulSetAutoDeletePVC` | `False` |
| `patternIngester.persistence.whenDeleted` | `Retain` |
| `patternIngester.persistence.whenScaled` | `Retain` |
| `ruler.enabled` | `True` |
| `ruler.statefulSetRecreateJob.enabled` | `False` |
| `ruler.replicas` | `0` |
| `ruler.service.type` | `ClusterIP` |
| `ruler.podDisruptionBudget.enabled` | `True` |
| `ruler.persistence.enabled` | `False` |
| `ruler.persistence.accessModes[0]` | `ReadWriteOnce` |
| `ruler.persistence.size` | `10Gi` |
| `overridesExporter.enabled` | `False` |
| `overridesExporter.replicas` | `0` |
| `overridesExporter.service.type` | `ClusterIP` |
| `overridesExporter.podDisruptionBudget.enabled` | `True` |
| `memcached.enabled` | `True` |
| `memcached.image.repository` | `memcached` |
| `memcached.image.tag` | `1.6.45-alpine` |
| `memcached.image.pullPolicy` | `IfNotPresent` |
| `memcached.podSecurityContext.runAsNonRoot` | `True` |
| `memcached.podSecurityContext.runAsUser` | `11211` |
| `memcached.podSecurityContext.runAsGroup` | `11211` |
| `memcached.podSecurityContext.fsGroup` | `11211` |
| `memcached.podSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `memcached.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `memcached.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `memcached.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `memcached.containerSecurityContext.runAsNonRoot` | `True` |
| `memcached.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `memcached.readinessProbe.tcpSocket.port` | `client` |
| `memcached.livenessProbe.tcpSocket.port` | `client` |
| `memcachedExporter.enabled` | `True` |
| `memcachedExporter.image.repository` | `prom/memcached-exporter` |
| `memcachedExporter.image.tag` | `v0.16.0` |
| `memcachedExporter.image.pullPolicy` | `IfNotPresent` |
| `memcachedExporter.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `memcachedExporter.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `memcachedExporter.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `memcachedExporter.containerSecurityContext.runAsNonRoot` | `True` |
| `memcachedExporter.containerSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `memcachedExporter.livenessProbe.httpGet.path` | `/metrics` |
| `memcachedExporter.livenessProbe.httpGet.port` | `http-metrics` |
| `memcachedExporter.readinessProbe.httpGet.path` | `/metrics` |
| `memcachedExporter.readinessProbe.httpGet.port` | `http-metrics` |
| `resultsCache.enabled` | `False` |
| `resultsCache.replicas` | `1` |
| `resultsCache.port` | `11211` |
| `resultsCache.podDisruptionBudget.enabled` | `True` |
| `resultsCache.statefulStrategy.type` | `RollingUpdate` |
| `resultsCache.persistence.enabled` | `False` |
| `resultsCache.persistence.storageSize` | `10G` |
| `resultsCache.persistence.mountPath` | `/data` |
| `chunksCache.enabled` | `False` |
| `chunksCache.replicas` | `1` |
| `chunksCache.port` | `11211` |
| `chunksCache.podDisruptionBudget.enabled` | `True` |
| `chunksCache.statefulStrategy.type` | `RollingUpdate` |
| `chunksCache.persistence.enabled` | `False` |
| `chunksCache.persistence.storageSize` | `10G` |
| `chunksCache.persistence.mountPath` | `/data` |
| `chunksCache.l2.enabled` | `False` |
| `chunksCache.l2.replicas` | `1` |
| `chunksCache.l2.port` | `11211` |
| `chunksCache.l2.podDisruptionBudget.enabled` | `True` |
| `chunksCache.l2.statefulStrategy.type` | `RollingUpdate` |
| `chunksCache.l2.persistence.enabled` | `False` |
| `chunksCache.l2.persistence.storageSize` | `10G` |
| `chunksCache.l2.persistence.mountPath` | `/data` |
| `rollout_operator.enabled` | `False` |
| `rollout_operator.podSecurityContext.fsGroup` | `10001` |
| `rollout_operator.podSecurityContext.runAsGroup` | `10001` |
| `rollout_operator.podSecurityContext.runAsNonRoot` | `True` |
| `rollout_operator.podSecurityContext.runAsUser` | `10001` |
| `rollout_operator.podSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `rollout_operator.securityContext.readOnlyRootFilesystem` | `True` |
| `rollout_operator.securityContext.capabilities.drop[0]` | `ALL` |
| `rollout_operator.securityContext.allowPrivilegeEscalation` | `False` |
| `rollout_operator.securityContext.runAsNonRoot` | `True` |
| `rollout_operator.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `rollout_operator.webhooks.enabled` | `True` |
| `minio.enabled` | `False` |
| `minio.replicas` | `1` |
| `minio.persistence.size` | `5Gi` |
| `minio.resources.requests.cpu` | `100m` |
| `minio.resources.requests.memory` | `128Mi` |
| `sidecar.image.registry` | `docker.io` |
| `sidecar.image.repository` | `kiwigrid/k8s-sidecar` |
| `sidecar.image.tag` | `2.10.0` |
| `sidecar.image.pullPolicy` | `IfNotPresent` |
| `sidecar.securityContext.readOnlyRootFilesystem` | `True` |
| `sidecar.securityContext.capabilities.drop[0]` | `ALL` |
| `sidecar.securityContext.allowPrivilegeEscalation` | `False` |
| `sidecar.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `sidecar.readinessProbe.enabled` | `True` |
| `sidecar.readinessProbe.httpGet.path` | `/healthz` |
| `sidecar.readinessProbe.httpGet.port` | `http-sidecar` |
| `sidecar.livenessProbe.enabled` | `True` |
| `sidecar.livenessProbe.httpGet.path` | `/healthz` |
| `sidecar.livenessProbe.httpGet.port` | `http-sidecar` |
| `sidecar.startupProbe.enabled` | `False` |
| `sidecar.rules.enabled` | `True` |
| `monitoring.multiCluster.enabled` | `False` |
| `monitoring.dashboards.enabled` | `False` |
| `monitoring.dashboards.grafanaOperator.enabled` | `False` |
| `monitoring.rules.enabled` | `False` |
| `monitoring.alerts.enabled` | `False` |
| `monitoring.serviceMonitor.enabled` | `False` |
| `monitoring.serviceMonitor.interval` | `15s` |
| `monitoring.serviceMonitor.scheme` | `http` |
| `monitoring.serviceMonitor.jobPrefix` | `{{ include "loki.namespace" $ }}/` |
| `tableManager.enabled` | `False` |
| `tableManager.service.type` | `ClusterIP` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `backend.autoscaling.enabled`
- `backend.enabled`
- `backend.kedaAutoscaling.enabled`
- `backend.persistence.enabled`
- `backend.statefulSetRecreateJob.enabled`
- `bloomBuilder.autoscaling.behavior.enabled`
- `bloomBuilder.autoscaling.enabled`
- `bloomBuilder.enabled`
- `bloomBuilder.kedaAutoscaling.enabled`
- `bloomBuilder.persistence.enabled`
- `bloomBuilder.statefulSetRecreateJob.enabled`
- `bloomGateway.enabled`
- `bloomGateway.persistence.enabled`
- `bloomGateway.statefulSetRecreateJob.enabled`
- `bloomPlanner.enabled`
- `bloomPlanner.persistence.enabled`
- `bloomPlanner.statefulSetRecreateJob.enabled`
- `chunksCache.enabled`
- `chunksCache.l2.enabled`
- `chunksCache.l2.persistence.enabled`
- `chunksCache.persistence.enabled`
- `compactor.enabled`
- `compactor.persistence.enabled`
- `compactor.statefulSetRecreateJob.enabled`
- `defaults.kedaAutoscaling.authentication.enabled`
- `distributor.autoscaling.behavior.enabled`
- `distributor.autoscaling.enabled`
- `distributor.enabled`
- `distributor.kedaAutoscaling.enabled`
- `gateway.autoscaling.enabled`
- `gateway.basicAuth.enabled`
- `gateway.enabled`
- `gateway.ingress.enabled`
- `gateway.kedaAutoscaling.enabled`
- `gateway.route.main.enabled`
- `indexGateway.enabled`
- `indexGateway.persistence.enabled`
- `indexGateway.statefulSetRecreateJob.enabled`
- `ingester.autoscaling.behavior.enabled`
- `ingester.autoscaling.enabled`
- `ingester.enabled`
- `ingester.kedaAutoscaling.enabled`
- `ingester.persistence.enabled`
- `ingester.statefulSetRecreateJob.enabled`
- `ingester.zoneAwareReplication.migration.enabled`
- `ingress.enabled`
- `loki.bloom_build.enabled`
- `loki.bloom_gateway.enabled`
- `loki.tracing.enabled`
- `loki.ui.enabled`
- `lokiCanary.enabled`
- `migrate.fromDistributed.enabled`
- `minio.enabled`
- `monitoring.alerts.enabled`
- `monitoring.dashboards.enabled`
- `monitoring.dashboards.grafanaOperator.enabled`
- `monitoring.multiCluster.enabled`
- `monitoring.rules.enabled`
- `monitoring.serviceMonitor.enabled`
- `networkPolicy.enabled`
- `overridesExporter.enabled`
- `patternIngester.enabled`
- `patternIngester.persistence.enabled`
- `patternIngester.statefulSetRecreateJob.enabled`
- `podDisruptionBudget.enabled`
- `querier.autoscaling.behavior.enabled`
- `querier.autoscaling.enabled`
- `querier.enabled`
- `querier.kedaAutoscaling.enabled`
- `queryFrontend.autoscaling.behavior.enabled`
- `queryFrontend.autoscaling.enabled`
- `queryFrontend.enabled`
- `queryFrontend.kedaAutoscaling.enabled`
- `queryScheduler.enabled`
- `read.autoscaling.enabled`
- `read.enabled`
- `read.kedaAutoscaling.enabled`
- `resultsCache.enabled`
- `resultsCache.persistence.enabled`
- `rollout_operator.enabled`
- `route.main.enabled`
- `ruler.persistence.enabled`
- `ruler.statefulSetRecreateJob.enabled`
- `sidecar.startupProbe.enabled`
- `singleBinary.autoscaling.behavior.enabled`
- `singleBinary.autoscaling.enabled`
- `singleBinary.kedaAutoscaling.enabled`
- `singleBinary.statefulSetRecreateJob.enabled`
- `tableManager.enabled`
- `test.enabled`
- `write.autoscaling.enabled`
- `write.enabled`
- `write.kedaAutoscaling.enabled`
- `write.statefulSetRecreateJob.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `backend.autoscaling.behavior`
- `backend.autoscaling.targetMemoryUtilizationPercentage`
- `backend.kedaAutoscaling.behavior`
- `backend.kedaAutoscaling.cooldownPeriod`
- `backend.kedaAutoscaling.fallback`
- `backend.kedaAutoscaling.pollingInterval`
- `backend.kedaAutoscaling.triggers`
- `backend.nodeSelector`
- `backend.resources`
- `backend.service.sessionAffinity`
- `backend.service.sessionAffinityConfig`
- `backend.tolerations`
- `bloomBuilder.autoscaling.behavior.scaleDown`
- `bloomBuilder.autoscaling.behavior.scaleUp`
- `bloomBuilder.autoscaling.customMetrics`
- `bloomBuilder.autoscaling.targetMemoryUtilizationPercentage`
- `bloomBuilder.kedaAutoscaling.behavior`
- `bloomBuilder.kedaAutoscaling.cooldownPeriod`
- `bloomBuilder.kedaAutoscaling.fallback`
- `bloomBuilder.kedaAutoscaling.pollingInterval`
- `bloomBuilder.kedaAutoscaling.triggers`
- `bloomBuilder.nodeSelector`
- `bloomBuilder.resources`
- `bloomBuilder.service.sessionAffinity`
- `bloomBuilder.service.sessionAffinityConfig`
- `bloomBuilder.tolerations`
- `bloomGateway.nodeSelector`
- `bloomGateway.resources`
- `bloomGateway.service.sessionAffinity`
- `bloomGateway.service.sessionAffinityConfig`
- `bloomGateway.tolerations`
- `bloomPlanner.nodeSelector`
- `bloomPlanner.resources`
- `bloomPlanner.service.sessionAffinity`
- `bloomPlanner.service.sessionAffinityConfig`
- `bloomPlanner.tolerations`
- `chunksCache.affinity`
- `chunksCache.l2.affinity`
- `chunksCache.l2.nodeSelector`
- `chunksCache.l2.resources`
- `chunksCache.l2.tolerations`
- `chunksCache.nodeSelector`
- `chunksCache.resources`
- `chunksCache.tolerations`
- `compactor.nodeSelector`
- `compactor.resources`
- `compactor.service.sessionAffinity`
- `compactor.service.sessionAffinityConfig`
- `compactor.tolerations`
- `defaults.kedaAutoscaling.authentication.authModes`
- `defaults.kedaAutoscaling.authentication.secretTargetRef`
- `defaults.kedaAutoscaling.customHeaders`
- `defaults.kedaAutoscaling.prometheusAddress`
- `defaults.nodeSelector`
- `defaults.tolerations`
- `distributor.autoscaling.behavior.scaleDown`
- `distributor.autoscaling.behavior.scaleUp`
- `distributor.autoscaling.customMetrics`
- `distributor.autoscaling.targetMemoryUtilizationPercentage`
- `distributor.kedaAutoscaling.behavior`
- `distributor.kedaAutoscaling.cooldownPeriod`
- `distributor.kedaAutoscaling.fallback`
- `distributor.kedaAutoscaling.pollingInterval`
- `distributor.kedaAutoscaling.triggers`
- `distributor.nodeSelector`
- `distributor.resources`
- `distributor.service.sessionAffinity`
- `distributor.service.sessionAffinityConfig`
- `distributor.tolerations`
- `gateway.autoscaling.behavior`
- `gateway.autoscaling.targetMemoryUtilizationPercentage`
- `gateway.basicAuth.existingSecret`
- `gateway.ingress.annotations`
- `gateway.ingress.ingressClassName`
- `gateway.ingress.labels`
- `gateway.kedaAutoscaling.behavior`
- `gateway.kedaAutoscaling.cooldownPeriod`
- `gateway.kedaAutoscaling.fallback`
- `gateway.kedaAutoscaling.pollingInterval`
- `gateway.kedaAutoscaling.triggers`
- `gateway.metrics.resources.limits`
- `gateway.metrics.resources.requests`
- `gateway.nodeSelector`
- `gateway.resources`
- `gateway.service.sessionAffinity`
- `gateway.service.sessionAffinityConfig`
- `gateway.tolerations`
- `indexGateway.nodeSelector`
- `indexGateway.resources`
- `indexGateway.service.sessionAffinity`
- `indexGateway.service.sessionAffinityConfig`
- `indexGateway.tolerations`
- `ingester.autoscaling.behavior.scaleDown`
- `ingester.autoscaling.behavior.scaleUp`
- `ingester.autoscaling.customMetrics`
- `ingester.autoscaling.targetMemoryUtilizationPercentage`
- `ingester.kedaAutoscaling.behavior`
- `ingester.kedaAutoscaling.cooldownPeriod`
- `ingester.kedaAutoscaling.fallback`
- `ingester.kedaAutoscaling.pollingInterval`
- `ingester.kedaAutoscaling.triggers`
- `ingester.nodeSelector`
- `ingester.resources`
- `ingester.service.sessionAffinity`
- `ingester.service.sessionAffinityConfig`
- `ingester.tolerations`
- `ingester.zoneAwareReplication.zoneA.extraAffinity`
- `ingester.zoneAwareReplication.zoneA.nodeSelector`
- `ingester.zoneAwareReplication.zoneB.extraAffinity`
- `ingester.zoneAwareReplication.zoneB.nodeSelector`
- `ingester.zoneAwareReplication.zoneC.extraAffinity`
- `ingester.zoneAwareReplication.zoneC.nodeSelector`
- `ingress.annotations`
- `ingress.ingressClassName`
- `ingress.labels`
- `ingress.tls`
- `lokiCanary.affinity`
- `lokiCanary.nodeSelector`
- `lokiCanary.resources`
- `lokiCanary.tolerations`
- `memcachedExporter.resources.limits`
- `memcachedExporter.resources.requests`
- `networkPolicy.ingress.namespaceSelector`
- `networkPolicy.ingress.podSelector`
- `overridesExporter.nodeSelector`
- `overridesExporter.resources`
- `overridesExporter.service.sessionAffinity`
- `overridesExporter.service.sessionAffinityConfig`
- `overridesExporter.tolerations`
- `patternIngester.nodeSelector`
- `patternIngester.resources`
- `patternIngester.tolerations`
- `querier.autoscaling.behavior.scaleDown`
- `querier.autoscaling.behavior.scaleUp`
- `querier.autoscaling.customMetrics`
- `querier.autoscaling.targetMemoryUtilizationPercentage`
- `querier.kedaAutoscaling.behavior`
- `querier.kedaAutoscaling.cooldownPeriod`
- `querier.kedaAutoscaling.fallback`
- `querier.kedaAutoscaling.pollingInterval`
- `querier.nodeSelector`
- `querier.resources`
- `querier.service.sessionAffinity`
- `querier.service.sessionAffinityConfig`
- `querier.tolerations`
- `queryFrontend.autoscaling.behavior.scaleDown`
- `queryFrontend.autoscaling.behavior.scaleUp`
- `queryFrontend.autoscaling.customMetrics`
- `queryFrontend.autoscaling.targetMemoryUtilizationPercentage`
- `queryFrontend.kedaAutoscaling.behavior`
- `queryFrontend.kedaAutoscaling.cooldownPeriod`
- `queryFrontend.kedaAutoscaling.fallback`
- `queryFrontend.kedaAutoscaling.pollingInterval`
- `queryFrontend.kedaAutoscaling.triggers`
- `queryFrontend.nodeSelector`
- `queryFrontend.resources`
- `queryFrontend.service.sessionAffinity`
- `queryFrontend.service.sessionAffinityConfig`
- `queryFrontend.tolerations`
- `queryScheduler.nodeSelector`
- `queryScheduler.resources`
- `queryScheduler.service.sessionAffinity`
- `queryScheduler.service.sessionAffinityConfig`
- `queryScheduler.tolerations`
- `read.autoscaling.behavior`
- `read.autoscaling.targetMemoryUtilizationPercentage`
- `read.kedaAutoscaling.behavior`
- `read.kedaAutoscaling.cooldownPeriod`
- `read.kedaAutoscaling.fallback`
- `read.kedaAutoscaling.pollingInterval`
- `read.kedaAutoscaling.triggers`
- `read.nodeSelector`
- `read.resources`
- `read.service.sessionAffinity`
- `read.service.sessionAffinityConfig`
- `read.tolerations`
- `resultsCache.affinity`
- `resultsCache.nodeSelector`
- `resultsCache.resources`
- `resultsCache.tolerations`
- `ruler.nodeSelector`
- `ruler.resources`
- `ruler.service.sessionAffinity`
- `ruler.service.sessionAffinityConfig`
- `ruler.tolerations`
- `sidecar.resources`
- `singleBinary.autoscaling.behavior.scaleDown`
- `singleBinary.autoscaling.behavior.scaleUp`
- `singleBinary.autoscaling.customMetrics`
- `singleBinary.autoscaling.targetMemoryUtilizationPercentage`
- `singleBinary.kedaAutoscaling.behavior`
- `singleBinary.kedaAutoscaling.cooldownPeriod`
- `singleBinary.kedaAutoscaling.fallback`
- `singleBinary.kedaAutoscaling.pollingInterval`
- `singleBinary.kedaAutoscaling.triggers`
- `singleBinary.nodeSelector`
- `singleBinary.resources`
- `singleBinary.service.sessionAffinity`
- `singleBinary.service.sessionAffinityConfig`
- `singleBinary.tolerations`
- `tableManager.nodeSelector`
- `tableManager.resources`
- `tableManager.service.sessionAffinity`
- `tableManager.service.sessionAffinityConfig`
- `tableManager.tolerations`
- `write.autoscaling.targetMemoryUtilizationPercentage`
- `write.kedaAutoscaling.behavior`
- `write.kedaAutoscaling.cooldownPeriod`
- `write.kedaAutoscaling.fallback`
- `write.kedaAutoscaling.pollingInterval`
- `write.kedaAutoscaling.triggers`
- `write.nodeSelector`
- `write.resources`
- `write.service.sessionAffinity`
- `write.service.sessionAffinityConfig`
- `write.tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get loki
argocd app diff loki
kubectl -n monitoring get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
