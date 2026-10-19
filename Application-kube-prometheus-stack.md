# kube-prometheus-stack

Prometheus, Alertmanager, Grafana, and the monitoring CRDs that connect exporters, scrape definitions, and alert rules.

**Use:** In use.  
**Namespace:** `monitoring`. **Argo CD project:** `default`.

Application definition: [argocd-apps/kube-prometheus-stack.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/kube-prometheus-stack.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://prometheus-community.github.io/helm-charts | `chart=kube-prometheus-stack` | `88.0.1` | `kube-prometheus-stack` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `kube-prometheus-stack` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/kube-prometheus-stack` | `main` | `kube-prometheus-stack` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`, `ServerSideApply=true`.

Ignored-difference rules are declared for:
- gateway.networking.k8s.io/HTTPRoute alertmanager-operated; paths: /spec/parentRefs/0/group, /spec/parentRefs/0/kind, /spec/rules/0/backendRefs/0/group, /spec/rules/0/backendRefs/0/kind, /spec/rules/0/backendRefs/0/weight
- gateway.networking.k8s.io/HTTPRoute kube-prometheus-stack-grafana; paths: /spec/parentRefs/0/group, /spec/parentRefs/0/kind, /spec/rules/0/backendRefs/0/group, /spec/rules/0/backendRefs/0/kind, /spec/rules/0/backendRefs/0/weight
- gateway.networking.k8s.io/HTTPRoute prometheus-operated; paths: /spec/parentRefs/0/group, /spec/parentRefs/0/kind, /spec/rules/0/backendRefs/0/group, /spec/rules/0/backendRefs/0/kind, /spec/rules/0/backendRefs/0/weight

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/kube-prometheus-stack/values.yaml

[charts/kube-prometheus-stack/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/kube-prometheus-stack/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `crds.enabled` | `True` |
| `crds.upgradeJob.enabled` | `False` |
| `crds.upgradeJob.image.busybox.registry` | `docker.io` |
| `crds.upgradeJob.image.busybox.repository` | `busybox` |
| `crds.upgradeJob.image.busybox.tag` | `latest` |
| `crds.upgradeJob.image.busybox.pullPolicy` | `IfNotPresent` |
| `crds.upgradeJob.image.kubectl.registry` | `registry.k8s.io` |
| `crds.upgradeJob.image.kubectl.repository` | `kubectl` |
| `crds.upgradeJob.image.kubectl.pullPolicy` | `IfNotPresent` |
| `crds.upgradeJob.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `crds.upgradeJob.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `crds.upgradeJob.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `crds.upgradeJob.podSecurityContext.fsGroup` | `65534` |
| `crds.upgradeJob.podSecurityContext.runAsGroup` | `65534` |
| `crds.upgradeJob.podSecurityContext.runAsNonRoot` | `True` |
| `crds.upgradeJob.podSecurityContext.runAsUser` | `65534` |
| `crds.upgradeJob.podSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `windowsMonitoring.enabled` | `False` |
| `prometheus-windows-exporter.prometheus.monitor.enabled` | `True` |
| `alertmanager.enabled` | `True` |
| `alertmanager.apiVersion` | `v2` |
| `alertmanager.networkPolicy.enabled` | `False` |
| `alertmanager.networkPolicy.egress.enabled` | `False` |
| `alertmanager.podDisruptionBudget.enabled` | `False` |
| `alertmanager.verticalPodAutoscaler.enabled` | `False` |
| `alertmanager.config.receivers[1].webhook_configs[0].url` | `http://robusta-runner.monitoring.svc.cluster.local/api/alerts` |
| `alertmanager.ingress.enabled` | `False` |
| `alertmanager.route.main.enabled` | `False` |
| `alertmanager.route.main.apiVersion` | `gateway.networking.k8s.io/v1` |
| `alertmanager.route.main.matches[0].path.type` | `PathPrefix` |
| `alertmanager.ingressPerReplica.enabled` | `False` |
| `alertmanager.ingressPerReplica.tlsSecretPerReplica.enabled` | `False` |
| `alertmanager.routePerReplica.main.enabled` | `False` |
| `alertmanager.routePerReplica.main.apiVersion` | `gateway.networking.k8s.io/v1` |
| `alertmanager.routePerReplica.main.matches[0].path.type` | `PathPrefix` |
| `alertmanager.service.enabled` | `True` |
| `alertmanager.service.ipDualStack.enabled` | `False` |
| `alertmanager.service.ipDualStack.ipFamilies[0]` | `IPv6` |
| `alertmanager.service.ipDualStack.ipFamilies[1]` | `IPv4` |
| `alertmanager.service.ipDualStack.ipFamilyPolicy` | `PreferDualStack` |
| `alertmanager.service.port` | `9093` |
| `alertmanager.service.targetPort` | `9093` |
| `alertmanager.service.nodePort` | `30903` |
| `alertmanager.service.externalTrafficPolicy` | `Cluster` |
| `alertmanager.service.sessionAffinity` | `None` |
| `alertmanager.service.sessionAffinityConfig.clientIP.timeoutSeconds` | `10800` |
| `alertmanager.service.type` | `ClusterIP` |
| `alertmanager.servicePerReplica.enabled` | `False` |
| `alertmanager.servicePerReplica.port` | `9093` |
| `alertmanager.servicePerReplica.targetPort` | `9093` |
| `alertmanager.servicePerReplica.type` | `ClusterIP` |
| `alertmanager.serviceMonitor.selfMonitor` | `True` |
| `alertmanager.serviceMonitor.sampleLimit` | `0` |
| `alertmanager.serviceMonitor.targetLimit` | `0` |
| `alertmanager.serviceMonitor.labelLimit` | `0` |
| `alertmanager.serviceMonitor.labelNameLengthLimit` | `0` |
| `alertmanager.serviceMonitor.labelValueLengthLimit` | `0` |
| `alertmanager.serviceMonitor.enableHttp2` | `True` |
| `alertmanager.alertmanagerSpec.image.registry` | `quay.io` |
| `alertmanager.alertmanagerSpec.image.repository` | `prometheus/alertmanager` |
| `alertmanager.alertmanagerSpec.image.tag` | `v0.33.1` |
| `alertmanager.alertmanagerSpec.image.pullPolicy` | `IfNotPresent` |
| `alertmanager.alertmanagerSpec.replicas` | `1` |
| `alertmanager.alertmanagerSpec.storage.volumeClaimTemplate.spec.storageClassName` | `longhorn` |
| `alertmanager.alertmanagerSpec.storage.volumeClaimTemplate.spec.resources.requests.storage` | `1Gi` |
| `alertmanager.alertmanagerSpec.resources.limits.cpu` | `100m` |
| `alertmanager.alertmanagerSpec.resources.limits.memory` | `100Mi` |
| `alertmanager.alertmanagerSpec.resources.requests.cpu` | `50m` |
| `alertmanager.alertmanagerSpec.resources.requests.memory` | `50Mi` |
| `alertmanager.alertmanagerSpec.securityContext.runAsGroup` | `2000` |
| `alertmanager.alertmanagerSpec.securityContext.runAsNonRoot` | `True` |
| `alertmanager.alertmanagerSpec.securityContext.runAsUser` | `1000` |
| `alertmanager.alertmanagerSpec.securityContext.fsGroup` | `2000` |
| `alertmanager.alertmanagerSpec.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `grafana.enabled` | `True` |
| `grafana.admin.existingSecret` | `grafana-admin-secret` |
| `grafana.ingress.enabled` | `False` |
| `grafana.ingress.path` | `/` |
| `grafana.persistence.enabled` | `True` |
| `grafana.persistence.type` | `pvc` |
| `grafana.persistence.storageClassName` | `longhorn` |
| `grafana.persistence.accessModes[0]` | `ReadWriteOnce` |
| `grafana.persistence.size` | `2Gi` |
| `grafana.persistence.finalizers[0]` | `kubernetes.io/pvc-protection` |
| `grafana.sidecar.dashboards.enabled` | `True` |
| `grafana.sidecar.dashboards.multicluster.global.enabled` | `False` |
| `grafana.sidecar.dashboards.multicluster.etcd.enabled` | `False` |
| `grafana.sidecar.datasources.enabled` | `True` |
| `grafana.sidecar.datasources.alertmanager.enabled` | `True` |
| `grafana.service.portName` | `http-web` |
| `grafana.serviceMonitor.enabled` | `True` |
| `kubernetesServiceMonitors.enabled` | `True` |
| `kubeApiServer.enabled` | `True` |
| `kubeApiServer.serviceMonitor.enabled` | `True` |
| `kubeApiServer.serviceMonitor.sampleLimit` | `0` |
| `kubeApiServer.serviceMonitor.targetLimit` | `0` |
| `kubeApiServer.serviceMonitor.labelLimit` | `0` |
| `kubeApiServer.serviceMonitor.labelNameLengthLimit` | `0` |
| `kubeApiServer.serviceMonitor.labelValueLengthLimit` | `0` |
| `kubeApiServer.serviceMonitor.jobLabel` | `component` |
| `kubeApiServer.serviceMonitor.selector.matchLabels.component` | `apiserver` |
| `kubeApiServer.serviceMonitor.selector.matchLabels.provider` | `kubernetes` |
| `kubeApiServer.serviceMonitor.metricRelabelings[0].action` | `drop` |
| `kubeApiServer.serviceMonitor.metricRelabelings[0].regex` | `(etcd_request\|apiserver_request_slo\|apiserver_request_sli\|apiserver_request)_duration_seconds_bucket;(0\.15\|0\.2\|0\.3\|0\.35\|0\.4\|0\.45\|0\.6\|0\.7\|0\.8\|0\.9\|1\.25\|1\.5\|1\.75\|2\|3\|3\.5\|4\|4\.5\|6\|7\|8\|9\|15\|20\|40\|45\|50)(\.0)?` |
| `kubeApiServer.serviceMonitor.metricRelabelings[0].sourceLabels[0]` | `__name__` |
| `kubeApiServer.serviceMonitor.metricRelabelings[0].sourceLabels[1]` | `le` |
| `kubelet.enabled` | `True` |
| `kubelet.namespace` | `kube-system` |
| `kubelet.serviceMonitor.enabled` | `True` |
| `kubelet.serviceMonitor.kubelet` | `True` |
| `kubelet.serviceMonitor.attachMetadata.node` | `False` |
| `kubelet.serviceMonitor.honorLabels` | `True` |
| `kubelet.serviceMonitor.honorTimestamps` | `True` |
| `kubelet.serviceMonitor.trackTimestampsStaleness` | `True` |
| `kubelet.serviceMonitor.sampleLimit` | `0` |
| `kubelet.serviceMonitor.targetLimit` | `0` |
| `kubelet.serviceMonitor.labelLimit` | `0` |
| `kubelet.serviceMonitor.labelNameLengthLimit` | `0` |
| `kubelet.serviceMonitor.labelValueLengthLimit` | `0` |
| `kubelet.serviceMonitor.https` | `True` |
| `kubelet.serviceMonitor.insecureSkipVerify` | `True` |
| `kubelet.serviceMonitor.probes` | `True` |
| `kubelet.serviceMonitor.resource` | `False` |
| `kubelet.serviceMonitor.resourcePath` | `/metrics/resource/v1alpha1` |
| `kubelet.serviceMonitor.resourceInterval` | `10s` |
| `kubelet.serviceMonitor.cAdvisor` | `True` |
| `kubelet.serviceMonitor.cAdvisorInterval` | `10s` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[0].sourceLabels[0]` | `__name__` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[0].action` | `drop` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[0].regex` | `container_cpu_(cfs_throttled_seconds_total\|load_average_10s\|system_seconds_total\|user_seconds_total)` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[1].sourceLabels[0]` | `__name__` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[1].action` | `drop` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[1].regex` | `container_fs_(io_current\|io_time_seconds_total\|io_time_weighted_seconds_total\|reads_merged_total\|sector_reads_total\|sector_writes_total\|writes_merged_total)` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[2].sourceLabels[0]` | `__name__` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[2].action` | `drop` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[2].regex` | `container_memory_(mapped_file\|swap)` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[3].sourceLabels[0]` | `__name__` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[3].action` | `drop` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[3].regex` | `container_(file_descriptors\|tasks_state\|threads_max)` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[4].sourceLabels[0]` | `__name__` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[4].sourceLabels[1]` | `scope` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[4].action` | `drop` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[4].regex` | `container_memory_failures_total;hierarchy` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[5].sourceLabels[0]` | `__name__` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[5].sourceLabels[1]` | `interface` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[5].action` | `drop` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[5].regex` | `container_network_.*;(cali\|cilium\|cni\|lxc\|nodelocaldns\|tunl).*` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[6].sourceLabels[0]` | `__name__` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[6].action` | `drop` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[6].regex` | `container_spec.*` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[7].sourceLabels[0]` | `id` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[7].sourceLabels[1]` | `pod` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[7].action` | `drop` |
| `kubelet.serviceMonitor.cAdvisorMetricRelabelings[7].regex` | `.+;` |
| `kubelet.serviceMonitor.cAdvisorRelabelings[0].action` | `replace` |
| `kubelet.serviceMonitor.cAdvisorRelabelings[0].sourceLabels[0]` | `__metrics_path__` |
| `kubelet.serviceMonitor.cAdvisorRelabelings[0].targetLabel` | `metrics_path` |
| `kubelet.serviceMonitor.probesRelabelings[0].action` | `replace` |
| `kubelet.serviceMonitor.probesRelabelings[0].sourceLabels[0]` | `__metrics_path__` |
| `kubelet.serviceMonitor.probesRelabelings[0].targetLabel` | `metrics_path` |
| `kubelet.serviceMonitor.resourceRelabelings[0].action` | `replace` |
| `kubelet.serviceMonitor.resourceRelabelings[0].sourceLabels[0]` | `__metrics_path__` |
| `kubelet.serviceMonitor.resourceRelabelings[0].targetLabel` | `metrics_path` |
| `kubelet.serviceMonitor.metricRelabelings[0].action` | `drop` |
| `kubelet.serviceMonitor.metricRelabelings[0].sourceLabels[0]` | `__name__` |
| `kubelet.serviceMonitor.metricRelabelings[0].sourceLabels[1]` | `le` |
| `kubelet.serviceMonitor.metricRelabelings[0].regex` | `(csi_operations\|storage_operation_duration)_seconds_bucket;(0.25\|2.5\|15\|25\|120\|600)(\.0)?` |
| `kubelet.serviceMonitor.relabelings[0].action` | `replace` |
| `kubelet.serviceMonitor.relabelings[0].sourceLabels[0]` | `__metrics_path__` |
| `kubelet.serviceMonitor.relabelings[0].targetLabel` | `metrics_path` |
| `kubeControllerManager.enabled` | `True` |
| `kubeControllerManager.service.enabled` | `True` |
| `kubeControllerManager.service.ipDualStack.enabled` | `False` |
| `kubeControllerManager.service.ipDualStack.ipFamilies[0]` | `IPv6` |
| `kubeControllerManager.service.ipDualStack.ipFamilies[1]` | `IPv4` |
| `kubeControllerManager.service.ipDualStack.ipFamilyPolicy` | `PreferDualStack` |
| `kubeControllerManager.serviceMonitor.enabled` | `True` |
| `kubeControllerManager.serviceMonitor.sampleLimit` | `0` |
| `kubeControllerManager.serviceMonitor.targetLimit` | `0` |
| `kubeControllerManager.serviceMonitor.labelLimit` | `0` |
| `kubeControllerManager.serviceMonitor.labelNameLengthLimit` | `0` |
| `kubeControllerManager.serviceMonitor.labelValueLengthLimit` | `0` |
| `kubeControllerManager.serviceMonitor.port` | `http-metrics` |
| `kubeControllerManager.serviceMonitor.jobLabel` | `jobLabel` |
| `coreDns.enabled` | `True` |
| `coreDns.service.enabled` | `True` |
| `coreDns.service.port` | `9153` |
| `coreDns.service.targetPort` | `9153` |
| `coreDns.service.ipDualStack.enabled` | `False` |
| `coreDns.service.ipDualStack.ipFamilies[0]` | `IPv6` |
| `coreDns.service.ipDualStack.ipFamilies[1]` | `IPv4` |
| `coreDns.service.ipDualStack.ipFamilyPolicy` | `PreferDualStack` |
| `coreDns.serviceMonitor.enabled` | `True` |
| `coreDns.serviceMonitor.sampleLimit` | `0` |
| `coreDns.serviceMonitor.targetLimit` | `0` |
| `coreDns.serviceMonitor.labelLimit` | `0` |
| `coreDns.serviceMonitor.labelNameLengthLimit` | `0` |
| `coreDns.serviceMonitor.labelValueLengthLimit` | `0` |
| `coreDns.serviceMonitor.port` | `http-metrics` |
| `coreDns.serviceMonitor.jobLabel` | `jobLabel` |
| `coreDns.serviceMonitor.bearerTokenFile` | `[credential value omitted]` |
| `kubeDns.enabled` | `False` |
| `kubeDns.service.dnsmasq.port` | `10054` |
| `kubeDns.service.dnsmasq.targetPort` | `10054` |
| `kubeDns.service.skydns.port` | `10055` |
| `kubeDns.service.skydns.targetPort` | `10055` |
| `kubeDns.service.ipDualStack.enabled` | `False` |
| `kubeDns.service.ipDualStack.ipFamilies[0]` | `IPv6` |
| `kubeDns.service.ipDualStack.ipFamilies[1]` | `IPv4` |
| `kubeDns.service.ipDualStack.ipFamilyPolicy` | `PreferDualStack` |
| `kubeDns.serviceMonitor.sampleLimit` | `0` |
| `kubeDns.serviceMonitor.targetLimit` | `0` |
| `kubeDns.serviceMonitor.labelLimit` | `0` |
| `kubeDns.serviceMonitor.labelNameLengthLimit` | `0` |
| `kubeDns.serviceMonitor.labelValueLengthLimit` | `0` |
| `kubeDns.serviceMonitor.jobLabel` | `jobLabel` |
| `kubeDns.serviceMonitor.bearerTokenFile` | `[credential value omitted]` |
| `kubeEtcd.enabled` | `True` |
| `kubeEtcd.service.enabled` | `True` |
| `kubeEtcd.service.port` | `2381` |
| `kubeEtcd.service.targetPort` | `2381` |
| `kubeEtcd.service.ipDualStack.enabled` | `False` |
| `kubeEtcd.service.ipDualStack.ipFamilies[0]` | `IPv6` |
| `kubeEtcd.service.ipDualStack.ipFamilies[1]` | `IPv4` |
| `kubeEtcd.service.ipDualStack.ipFamilyPolicy` | `PreferDualStack` |
| `kubeEtcd.serviceMonitor.enabled` | `True` |
| `kubeEtcd.serviceMonitor.sampleLimit` | `0` |
| `kubeEtcd.serviceMonitor.targetLimit` | `0` |
| `kubeEtcd.serviceMonitor.labelLimit` | `0` |
| `kubeEtcd.serviceMonitor.labelNameLengthLimit` | `0` |
| `kubeEtcd.serviceMonitor.labelValueLengthLimit` | `0` |
| `kubeEtcd.serviceMonitor.scheme` | `http` |
| `kubeEtcd.serviceMonitor.insecureSkipVerify` | `False` |
| `kubeEtcd.serviceMonitor.port` | `http-metrics` |
| `kubeEtcd.serviceMonitor.jobLabel` | `jobLabel` |
| `kubeEtcd.serviceMonitor.bearerTokenFile` | `[credential value omitted]` |
| `kubeScheduler.enabled` | `True` |
| `kubeScheduler.service.enabled` | `True` |
| `kubeScheduler.service.ipDualStack.enabled` | `False` |
| `kubeScheduler.service.ipDualStack.ipFamilies[0]` | `IPv6` |
| `kubeScheduler.service.ipDualStack.ipFamilies[1]` | `IPv4` |
| `kubeScheduler.service.ipDualStack.ipFamilyPolicy` | `PreferDualStack` |
| `kubeScheduler.serviceMonitor.enabled` | `True` |
| `kubeScheduler.serviceMonitor.sampleLimit` | `0` |
| `kubeScheduler.serviceMonitor.targetLimit` | `0` |
| `kubeScheduler.serviceMonitor.labelLimit` | `0` |
| `kubeScheduler.serviceMonitor.labelNameLengthLimit` | `0` |
| `kubeScheduler.serviceMonitor.labelValueLengthLimit` | `0` |
| `kubeScheduler.serviceMonitor.port` | `http-metrics` |
| `kubeScheduler.serviceMonitor.jobLabel` | `jobLabel` |
| `kubeScheduler.serviceMonitor.resource.enabled` | `False` |
| `kubeProxy.enabled` | `False` |
| `kubeProxy.service.enabled` | `True` |
| `kubeProxy.service.port` | `10249` |
| `kubeProxy.service.targetPort` | `10249` |
| `kubeProxy.service.ipDualStack.enabled` | `False` |
| `kubeProxy.service.ipDualStack.ipFamilies[0]` | `IPv6` |
| `kubeProxy.service.ipDualStack.ipFamilies[1]` | `IPv4` |
| `kubeProxy.service.ipDualStack.ipFamilyPolicy` | `PreferDualStack` |
| `kubeProxy.serviceMonitor.enabled` | `True` |
| `kubeProxy.serviceMonitor.sampleLimit` | `0` |
| `kubeProxy.serviceMonitor.targetLimit` | `0` |
| `kubeProxy.serviceMonitor.labelLimit` | `0` |
| `kubeProxy.serviceMonitor.labelNameLengthLimit` | `0` |
| `kubeProxy.serviceMonitor.labelValueLengthLimit` | `0` |
| `kubeProxy.serviceMonitor.port` | `http-metrics` |
| `kubeProxy.serviceMonitor.jobLabel` | `jobLabel` |
| `kubeProxy.serviceMonitor.https` | `False` |
| `kubeProxy.serviceMonitor.bearerTokenFile` | `[credential value omitted]` |
| `kubeStateMetrics.enabled` | `True` |
| `kube-state-metrics.releaseLabel` | `True` |
| `kube-state-metrics.prometheusScrape` | `False` |
| `kube-state-metrics.prometheus.monitor.enabled` | `True` |
| `kube-state-metrics.prometheus.monitor.http.honorLabels` | `True` |
| `kube-state-metrics.prometheus.monitor.metrics.honorLabels` | `True` |
| `nodeExporter.enabled` | `True` |
| `nodeExporter.operatingSystems.linux.enabled` | `True` |
| `nodeExporter.operatingSystems.aix.enabled` | `True` |
| `nodeExporter.operatingSystems.darwin.enabled` | `True` |
| `prometheus-node-exporter.service.portName` | `http-metrics` |
| `prometheus-node-exporter.service.ipDualStack.enabled` | `False` |
| `prometheus-node-exporter.service.ipDualStack.ipFamilies[0]` | `IPv6` |
| `prometheus-node-exporter.service.ipDualStack.ipFamilies[1]` | `IPv4` |
| `prometheus-node-exporter.service.ipDualStack.ipFamilyPolicy` | `PreferDualStack` |
| `prometheus-node-exporter.service.labels.jobLabel` | `node-exporter` |
| `prometheus-node-exporter.image.distroless` | `True` |
| `prometheus-node-exporter.prometheus.monitor.enabled` | `True` |
| `prometheus-node-exporter.prometheus.podMonitor.enabled` | `False` |
| `prometheusOperator.enabled` | `True` |
| `prometheusOperator.tls.enabled` | `True` |
| `prometheusOperator.livenessProbe.enabled` | `True` |
| `prometheusOperator.readinessProbe.enabled` | `True` |
| `prometheusOperator.admissionWebhooks.enabled` | `True` |
| `prometheusOperator.admissionWebhooks.deployment.enabled` | `False` |
| `prometheusOperator.admissionWebhooks.deployment.replicas` | `1` |
| `prometheusOperator.admissionWebhooks.deployment.podDisruptionBudget.enabled` | `False` |
| `prometheusOperator.admissionWebhooks.deployment.tls.enabled` | `True` |
| `prometheusOperator.admissionWebhooks.deployment.service.ipDualStack.enabled` | `False` |
| `prometheusOperator.admissionWebhooks.deployment.service.ipDualStack.ipFamilies[0]` | `IPv6` |
| `prometheusOperator.admissionWebhooks.deployment.service.ipDualStack.ipFamilies[1]` | `IPv4` |
| `prometheusOperator.admissionWebhooks.deployment.service.ipDualStack.ipFamilyPolicy` | `PreferDualStack` |
| `prometheusOperator.admissionWebhooks.deployment.service.nodePort` | `31080` |
| `prometheusOperator.admissionWebhooks.deployment.service.nodePortTls` | `31443` |
| `prometheusOperator.admissionWebhooks.deployment.service.externalTrafficPolicy` | `Cluster` |
| `prometheusOperator.admissionWebhooks.deployment.service.type` | `ClusterIP` |
| `prometheusOperator.admissionWebhooks.deployment.image.registry` | `quay.io` |
| `prometheusOperator.admissionWebhooks.deployment.image.repository` | `prometheus-operator/admission-webhook` |
| `prometheusOperator.admissionWebhooks.deployment.image.pullPolicy` | `IfNotPresent` |
| `prometheusOperator.admissionWebhooks.deployment.livenessProbe.enabled` | `True` |
| `prometheusOperator.admissionWebhooks.deployment.readinessProbe.enabled` | `True` |
| `prometheusOperator.admissionWebhooks.deployment.resources.limits.cpu` | `200m` |
| `prometheusOperator.admissionWebhooks.deployment.resources.limits.memory` | `200Mi` |
| `prometheusOperator.admissionWebhooks.deployment.resources.requests.cpu` | `100m` |
| `prometheusOperator.admissionWebhooks.deployment.resources.requests.memory` | `100Mi` |
| `prometheusOperator.admissionWebhooks.deployment.securityContext.fsGroup` | `65534` |
| `prometheusOperator.admissionWebhooks.deployment.securityContext.runAsGroup` | `65534` |
| `prometheusOperator.admissionWebhooks.deployment.securityContext.runAsNonRoot` | `True` |
| `prometheusOperator.admissionWebhooks.deployment.securityContext.runAsUser` | `65534` |
| `prometheusOperator.admissionWebhooks.deployment.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `prometheusOperator.admissionWebhooks.deployment.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `prometheusOperator.admissionWebhooks.deployment.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `prometheusOperator.admissionWebhooks.deployment.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `prometheusOperator.admissionWebhooks.patch.enabled` | `True` |
| `prometheusOperator.admissionWebhooks.patch.image.registry` | `ghcr.io` |
| `prometheusOperator.admissionWebhooks.patch.image.repository` | `jkroepke/kube-webhook-certgen` |
| `prometheusOperator.admissionWebhooks.patch.image.tag` | `1.8.5` |
| `prometheusOperator.admissionWebhooks.patch.image.pullPolicy` | `IfNotPresent` |
| `prometheusOperator.admissionWebhooks.patch.securityContext.runAsGroup` | `2000` |
| `prometheusOperator.admissionWebhooks.patch.securityContext.runAsNonRoot` | `True` |
| `prometheusOperator.admissionWebhooks.patch.securityContext.runAsUser` | `2000` |
| `prometheusOperator.admissionWebhooks.patch.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `prometheusOperator.admissionWebhooks.createSecretJob.securityContext.allowPrivilegeEscalation` | `False` |
| `prometheusOperator.admissionWebhooks.createSecretJob.securityContext.readOnlyRootFilesystem` | `True` |
| `prometheusOperator.admissionWebhooks.createSecretJob.securityContext.capabilities.drop[0]` | `ALL` |
| `prometheusOperator.admissionWebhooks.patchWebhookJob.securityContext.allowPrivilegeEscalation` | `False` |
| `prometheusOperator.admissionWebhooks.patchWebhookJob.securityContext.readOnlyRootFilesystem` | `True` |
| `prometheusOperator.admissionWebhooks.patchWebhookJob.securityContext.capabilities.drop[0]` | `ALL` |
| `prometheusOperator.admissionWebhooks.certManager.enabled` | `False` |
| `prometheusOperator.networkPolicy.enabled` | `False` |
| `prometheusOperator.service.ipDualStack.enabled` | `False` |
| `prometheusOperator.service.ipDualStack.ipFamilies[0]` | `IPv6` |
| `prometheusOperator.service.ipDualStack.ipFamilies[1]` | `IPv4` |
| `prometheusOperator.service.ipDualStack.ipFamilyPolicy` | `PreferDualStack` |
| `prometheusOperator.service.nodePort` | `30080` |
| `prometheusOperator.service.nodePortTls` | `30443` |
| `prometheusOperator.service.externalTrafficPolicy` | `Cluster` |
| `prometheusOperator.service.type` | `ClusterIP` |
| `prometheusOperator.podDisruptionBudget.enabled` | `False` |
| `prometheusOperator.kubeletService.enabled` | `True` |
| `prometheusOperator.kubeletService.namespace` | `kube-system` |
| `prometheusOperator.serviceMonitor.selfMonitor` | `True` |
| `prometheusOperator.serviceMonitor.sampleLimit` | `0` |
| `prometheusOperator.serviceMonitor.targetLimit` | `0` |
| `prometheusOperator.serviceMonitor.labelLimit` | `0` |
| `prometheusOperator.serviceMonitor.labelNameLengthLimit` | `0` |
| `prometheusOperator.serviceMonitor.labelValueLengthLimit` | `0` |
| `prometheusOperator.resources.limits.cpu` | `200m` |
| `prometheusOperator.resources.limits.memory` | `200Mi` |
| `prometheusOperator.resources.requests.cpu` | `100m` |
| `prometheusOperator.resources.requests.memory` | `100Mi` |
| `prometheusOperator.env.GOGC` | `30` |
| `prometheusOperator.securityContext.fsGroup` | `65534` |
| `prometheusOperator.securityContext.runAsGroup` | `65534` |
| `prometheusOperator.securityContext.runAsNonRoot` | `True` |
| `prometheusOperator.securityContext.runAsUser` | `65534` |
| `prometheusOperator.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `prometheusOperator.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `prometheusOperator.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `prometheusOperator.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `prometheusOperator.verticalPodAutoscaler.enabled` | `False` |
| `prometheusOperator.image.registry` | `quay.io` |
| `prometheusOperator.image.repository` | `prometheus-operator/prometheus-operator` |
| `prometheusOperator.image.pullPolicy` | `IfNotPresent` |
| `prometheusOperator.prometheusConfigReloader.image.registry` | `quay.io` |
| `prometheusOperator.prometheusConfigReloader.image.repository` | `prometheus-operator/prometheus-config-reloader` |
| `prometheusOperator.prometheusConfigReloader.resources.requests.cpu` | `200m` |
| `prometheusOperator.prometheusConfigReloader.resources.requests.memory` | `50Mi` |
| `prometheusOperator.prometheusConfigReloader.resources.limits.cpu` | `200m` |
| `prometheusOperator.prometheusConfigReloader.resources.limits.memory` | `50Mi` |
| `prometheusOperator.thanosImage.registry` | `quay.io` |
| `prometheusOperator.thanosImage.repository` | `thanos/thanos` |
| `prometheusOperator.thanosImage.tag` | `v0.42.4` |
| `prometheus.enabled` | `True` |
| `prometheus.networkPolicy.enabled` | `False` |
| `prometheus.thanosService.enabled` | `False` |
| `prometheus.thanosService.externalTrafficPolicy` | `Cluster` |
| `prometheus.thanosService.type` | `ClusterIP` |
| `prometheus.thanosService.ipDualStack.enabled` | `False` |
| `prometheus.thanosService.ipDualStack.ipFamilies[0]` | `IPv6` |
| `prometheus.thanosService.ipDualStack.ipFamilies[1]` | `IPv4` |
| `prometheus.thanosService.ipDualStack.ipFamilyPolicy` | `PreferDualStack` |
| `prometheus.thanosService.portName` | `grpc` |
| `prometheus.thanosService.port` | `10901` |
| `prometheus.thanosService.targetPort` | `grpc` |
| `prometheus.thanosService.httpPortName` | `http` |
| `prometheus.thanosService.httpPort` | `10902` |
| `prometheus.thanosService.targetHttpPort` | `http` |
| `prometheus.thanosService.clusterIP` | `None` |
| `prometheus.thanosService.nodePort` | `30901` |
| `prometheus.thanosService.httpNodePort` | `30902` |
| `prometheus.thanosServiceMonitor.enabled` | `False` |
| `prometheus.thanosServiceExternal.enabled` | `False` |
| `prometheus.thanosServiceExternal.port` | `10901` |
| `prometheus.thanosServiceExternal.targetPort` | `grpc` |
| `prometheus.thanosServiceExternal.type` | `LoadBalancer` |
| `prometheus.service.enabled` | `True` |
| `prometheus.service.ipDualStack.enabled` | `False` |
| `prometheus.service.ipDualStack.ipFamilies[0]` | `IPv6` |
| `prometheus.service.ipDualStack.ipFamilies[1]` | `IPv4` |
| `prometheus.service.ipDualStack.ipFamilyPolicy` | `PreferDualStack` |
| `prometheus.service.port` | `9090` |
| `prometheus.service.targetPort` | `9090` |
| `prometheus.service.reloaderWebPort` | `8080` |
| `prometheus.service.nodePort` | `30090` |
| `prometheus.service.externalTrafficPolicy` | `Cluster` |
| `prometheus.service.type` | `ClusterIP` |
| `prometheus.service.publishNotReadyAddresses` | `False` |
| `prometheus.service.sessionAffinity` | `None` |
| `prometheus.service.sessionAffinityConfig.clientIP.timeoutSeconds` | `10800` |
| `prometheus.servicePerReplica.enabled` | `False` |
| `prometheus.servicePerReplica.port` | `9090` |
| `prometheus.servicePerReplica.targetPort` | `9090` |
| `prometheus.servicePerReplica.type` | `ClusterIP` |
| `prometheus.servicePerReplica.ipDualStack.enabled` | `False` |
| `prometheus.podDisruptionBudget.enabled` | `False` |
| `prometheus.verticalPodAutoscaler.enabled` | `False` |
| `prometheus.thanosIngress.enabled` | `False` |
| `prometheus.thanosIngress.servicePort` | `10901` |
| `prometheus.thanosIngress.nodePort` | `30901` |
| `prometheus.ingress.enabled` | `False` |
| `prometheus.route.main.enabled` | `False` |
| `prometheus.route.main.apiVersion` | `gateway.networking.k8s.io/v1` |
| `prometheus.route.main.matches[0].path.type` | `PathPrefix` |
| `prometheus.ingressPerReplica.enabled` | `False` |
| `prometheus.ingressPerReplica.tlsSecretPerReplica.enabled` | `False` |
| `prometheus.routePerReplica.main.enabled` | `False` |
| `prometheus.routePerReplica.main.apiVersion` | `gateway.networking.k8s.io/v1` |
| `prometheus.routePerReplica.main.matches[0].path.type` | `PathPrefix` |
| `prometheus.serviceMonitor.selfMonitor` | `True` |
| `prometheus.serviceMonitor.sampleLimit` | `0` |
| `prometheus.serviceMonitor.targetLimit` | `0` |
| `prometheus.serviceMonitor.labelLimit` | `0` |
| `prometheus.serviceMonitor.labelNameLengthLimit` | `0` |
| `prometheus.serviceMonitor.labelValueLengthLimit` | `0` |
| `prometheus.prometheusSpec.image.registry` | `quay.io` |
| `prometheus.prometheusSpec.image.repository` | `prometheus/prometheus` |
| `prometheus.prometheusSpec.image.tag` | `v3.13.2-distroless` |
| `prometheus.prometheusSpec.image.pullPolicy` | `IfNotPresent` |
| `prometheus.prometheusSpec.replicas` | `1` |
| `prometheus.prometheusSpec.resources.limits.cpu` | `500m` |
| `prometheus.prometheusSpec.resources.limits.memory` | `1000Mi` |
| `prometheus.prometheusSpec.resources.requests.cpu` | `250m` |
| `prometheus.prometheusSpec.resources.requests.memory` | `500Mi` |
| `prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.storageClassName` | `longhorn` |
| `prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage` | `20Gi` |
| `prometheus.prometheusSpec.securityContext.runAsGroup` | `2000` |
| `prometheus.prometheusSpec.securityContext.runAsNonRoot` | `True` |
| `prometheus.prometheusSpec.securityContext.runAsUser` | `1000` |
| `prometheus.prometheusSpec.securityContext.fsGroup` | `2000` |
| `prometheus.prometheusSpec.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `thanosRuler.enabled` | `False` |
| `thanosRuler.podDisruptionBudget.enabled` | `False` |
| `thanosRuler.ingress.enabled` | `False` |
| `thanosRuler.route.main.enabled` | `False` |
| `thanosRuler.route.main.apiVersion` | `gateway.networking.k8s.io/v1` |
| `thanosRuler.route.main.matches[0].path.type` | `PathPrefix` |
| `thanosRuler.service.enabled` | `True` |
| `thanosRuler.service.ipDualStack.enabled` | `False` |
| `thanosRuler.service.ipDualStack.ipFamilies[0]` | `IPv6` |
| `thanosRuler.service.ipDualStack.ipFamilies[1]` | `IPv4` |
| `thanosRuler.service.ipDualStack.ipFamilyPolicy` | `PreferDualStack` |
| `thanosRuler.service.port` | `10902` |
| `thanosRuler.service.targetPort` | `10902` |
| `thanosRuler.service.nodePort` | `30905` |
| `thanosRuler.service.externalTrafficPolicy` | `Cluster` |
| `thanosRuler.service.type` | `ClusterIP` |
| `thanosRuler.serviceMonitor.selfMonitor` | `True` |
| `thanosRuler.serviceMonitor.sampleLimit` | `0` |
| `thanosRuler.serviceMonitor.targetLimit` | `0` |
| `thanosRuler.serviceMonitor.labelLimit` | `0` |
| `thanosRuler.serviceMonitor.labelNameLengthLimit` | `0` |
| `thanosRuler.serviceMonitor.labelValueLengthLimit` | `0` |
| `thanosRuler.thanosRulerSpec.image.registry` | `quay.io` |
| `thanosRuler.thanosRulerSpec.image.repository` | `thanos/thanos` |
| `thanosRuler.thanosRulerSpec.image.tag` | `v0.42.4` |
| `thanosRuler.thanosRulerSpec.replicas` | `1` |
| `thanosRuler.thanosRulerSpec.storage.volumeClaimTemplate.spec.storageClassName` | `longhorn` |
| `thanosRuler.thanosRulerSpec.storage.volumeClaimTemplate.spec.resources.requests.storage` | `5Gi` |
| `thanosRuler.thanosRulerSpec.resources.requests.memory` | `400Mi` |
| `thanosRuler.thanosRulerSpec.securityContext.runAsGroup` | `2000` |
| `thanosRuler.thanosRulerSpec.securityContext.runAsNonRoot` | `True` |
| `thanosRuler.thanosRulerSpec.securityContext.runAsUser` | `1000` |
| `thanosRuler.thanosRulerSpec.securityContext.fsGroup` | `2000` |
| `thanosRuler.thanosRulerSpec.securityContext.seccompProfile.type` | `RuntimeDefault` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `alertmanager.ingress.enabled`
- `alertmanager.ingressPerReplica.enabled`
- `alertmanager.ingressPerReplica.tlsSecretPerReplica.enabled`
- `alertmanager.networkPolicy.egress.enabled`
- `alertmanager.networkPolicy.enabled`
- `alertmanager.podDisruptionBudget.enabled`
- `alertmanager.route.main.enabled`
- `alertmanager.routePerReplica.main.enabled`
- `alertmanager.service.ipDualStack.enabled`
- `alertmanager.servicePerReplica.enabled`
- `alertmanager.verticalPodAutoscaler.enabled`
- `coreDns.service.ipDualStack.enabled`
- `crds.upgradeJob.enabled`
- `grafana.ingress.enabled`
- `grafana.sidecar.dashboards.multicluster.etcd.enabled`
- `grafana.sidecar.dashboards.multicluster.global.enabled`
- `kubeControllerManager.service.ipDualStack.enabled`
- `kubeDns.enabled`
- `kubeDns.service.ipDualStack.enabled`
- `kubeEtcd.service.ipDualStack.enabled`
- `kubeProxy.enabled`
- `kubeProxy.service.ipDualStack.enabled`
- `kubeScheduler.service.ipDualStack.enabled`
- `kubeScheduler.serviceMonitor.resource.enabled`
- `prometheus-node-exporter.prometheus.podMonitor.enabled`
- `prometheus-node-exporter.service.ipDualStack.enabled`
- `prometheus.ingress.enabled`
- `prometheus.ingressPerReplica.enabled`
- `prometheus.ingressPerReplica.tlsSecretPerReplica.enabled`
- `prometheus.networkPolicy.enabled`
- `prometheus.podDisruptionBudget.enabled`
- `prometheus.route.main.enabled`
- `prometheus.routePerReplica.main.enabled`
- `prometheus.service.ipDualStack.enabled`
- `prometheus.servicePerReplica.enabled`
- `prometheus.servicePerReplica.ipDualStack.enabled`
- `prometheus.thanosIngress.enabled`
- `prometheus.thanosService.enabled`
- `prometheus.thanosService.ipDualStack.enabled`
- `prometheus.thanosServiceExternal.enabled`
- `prometheus.thanosServiceMonitor.enabled`
- `prometheus.verticalPodAutoscaler.enabled`
- `prometheusOperator.admissionWebhooks.certManager.enabled`
- `prometheusOperator.admissionWebhooks.deployment.enabled`
- `prometheusOperator.admissionWebhooks.deployment.podDisruptionBudget.enabled`
- `prometheusOperator.admissionWebhooks.deployment.service.ipDualStack.enabled`
- `prometheusOperator.networkPolicy.enabled`
- `prometheusOperator.podDisruptionBudget.enabled`
- `prometheusOperator.service.ipDualStack.enabled`
- `prometheusOperator.verticalPodAutoscaler.enabled`
- `thanosRuler.enabled`
- `thanosRuler.ingress.enabled`
- `thanosRuler.podDisruptionBudget.enabled`
- `thanosRuler.route.main.enabled`
- `thanosRuler.service.ipDualStack.enabled`
- `windowsMonitoring.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `alertmanager.alertmanagerSpec.affinity`
- `alertmanager.alertmanagerSpec.nodeSelector`
- `alertmanager.alertmanagerSpec.tolerations`
- `alertmanager.ingress.annotations`
- `alertmanager.ingress.hosts`
- `alertmanager.ingress.ingressClassName`
- `alertmanager.ingress.labels`
- `alertmanager.ingress.paths`
- `alertmanager.ingress.tls`
- `alertmanager.ingressPerReplica.annotations`
- `alertmanager.ingressPerReplica.hostDomain`
- `alertmanager.ingressPerReplica.hostPrefix`
- `alertmanager.ingressPerReplica.ingressClassName`
- `alertmanager.ingressPerReplica.labels`
- `alertmanager.ingressPerReplica.paths`
- `alertmanager.ingressPerReplica.tlsSecretName`
- `alertmanager.networkPolicy.additionalIngress`
- `alertmanager.verticalPodAutoscaler.controlledResources`
- `crds.upgradeJob.affinity`
- `crds.upgradeJob.nodeSelector`
- `crds.upgradeJob.resources`
- `crds.upgradeJob.tolerations`
- `defaultRules.additionalRuleGroupAnnotations.kubernetesResources`
- `defaultRules.additionalRuleGroupLabels.kubernetesResources`
- `grafana.ingress.annotations`
- `grafana.ingress.hosts`
- `grafana.ingress.labels`
- `grafana.ingress.tls`
- `prometheus.ingress.annotations`
- `prometheus.ingress.hosts`
- `prometheus.ingress.ingressClassName`
- `prometheus.ingress.labels`
- `prometheus.ingress.paths`
- `prometheus.ingress.tls`
- `prometheus.ingressPerReplica.annotations`
- `prometheus.ingressPerReplica.hostDomain`
- `prometheus.ingressPerReplica.hostPrefix`
- `prometheus.ingressPerReplica.ingressClassName`
- `prometheus.ingressPerReplica.labels`
- `prometheus.ingressPerReplica.paths`
- `prometheus.ingressPerReplica.tlsSecretName`
- `prometheus.prometheusSpec.affinity`
- `prometheus.prometheusSpec.nodeSelector`
- `prometheus.prometheusSpec.tolerations`
- `prometheus.thanosIngress.annotations`
- `prometheus.thanosIngress.hosts`
- `prometheus.thanosIngress.ingressClassName`
- `prometheus.thanosIngress.labels`
- `prometheus.thanosIngress.paths`
- `prometheus.thanosIngress.tls`
- `prometheus.verticalPodAutoscaler.controlledResources`
- `prometheusOperator.admissionWebhooks.deployment.affinity`
- `prometheusOperator.admissionWebhooks.deployment.nodeSelector`
- `prometheusOperator.admissionWebhooks.deployment.tolerations`
- `prometheusOperator.admissionWebhooks.patch.affinity`
- `prometheusOperator.admissionWebhooks.patch.nodeSelector`
- `prometheusOperator.admissionWebhooks.patch.resources`
- `prometheusOperator.admissionWebhooks.patch.tolerations`
- `prometheusOperator.affinity`
- `prometheusOperator.nodeSelector`
- `prometheusOperator.tolerations`
- `prometheusOperator.verticalPodAutoscaler.controlledResources`
- `thanosRuler.ingress.annotations`
- `thanosRuler.ingress.hosts`
- `thanosRuler.ingress.ingressClassName`
- `thanosRuler.ingress.labels`
- `thanosRuler.ingress.paths`
- `thanosRuler.ingress.tls`
- `thanosRuler.thanosRulerSpec.affinity`
- `thanosRuler.thanosRulerSpec.alertRelabelConfigs.existingSecret`
- `thanosRuler.thanosRulerSpec.alertmanagersConfig.existingSecret`
- `thanosRuler.thanosRulerSpec.nodeSelector`
- `thanosRuler.thanosRulerSpec.objectStorageConfig.existingSecret`
- `thanosRuler.thanosRulerSpec.queryConfig.existingSecret`
- `thanosRuler.thanosRulerSpec.tolerations`
- `thanosRuler.thanosRulerSpec.tracingConfig.existingSecret`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| SealedSecret | `alertmanager-discord` | Encrypted credential delivery; payload omitted. | [manifests/kube-prometheus-stack/alertmanager-discord-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/kube-prometheus-stack/alertmanager-discord-secret.yaml) |
| HTTPRoute | `alertmanager-operated` | Gateway: traefik/traefik-gateway; Backends: alertmanager-operated:9093; Hosts: alertmanager.k8s.harish2k01.xyz | [manifests/kube-prometheus-stack/alertmanager-httproute.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/kube-prometheus-stack/alertmanager-httproute.yaml) |
| SealedSecret | `grafana-admin-secret` | Encrypted credential delivery; payload omitted. | [manifests/kube-prometheus-stack/grafana-admin-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/kube-prometheus-stack/grafana-admin-secret.yaml) |
| HTTPRoute | `kube-prometheus-stack-grafana` | Gateway: traefik/traefik-gateway; Backends: kube-prometheus-stack-grafana:80; Hosts: grafana.k8s.harish2k01.xyz | [manifests/kube-prometheus-stack/grafana-httproute.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/kube-prometheus-stack/grafana-httproute.yaml) |
| HTTPRoute | `prometheus-operated` | Gateway: traefik/traefik-gateway; Backends: prometheus-operated:9090; Hosts: prometheus.k8s.harish2k01.xyz | [manifests/kube-prometheus-stack/prometheus-httproute.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/kube-prometheus-stack/prometheus-httproute.yaml) |
| ScrapeConfig | `rpi3-scrape-config` | Prometheus monitoring integration; target selectors/rules are in the linked source. | [manifests/kube-prometheus-stack/raspberrypi-scrapeconfig.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/kube-prometheus-stack/raspberrypi-scrapeconfig.yaml) |

## Operations

```sh
argocd app get kube-prometheus-stack
argocd app diff kube-prometheus-stack
kubectl -n monitoring get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
