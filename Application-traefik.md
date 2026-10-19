# traefik

Gateway API data plane for HTTP routing and TLS termination, exposed through a LoadBalancer Service.

**Use:** In use.  
**Namespace:** `traefik`. **Argo CD project:** `default`.

Application definition: [argocd-apps/traefik.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/traefik.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://traefik.github.io/charts | `chart=traefik` | `41.1.0` | `traefik` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `traefik` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/traefik` | `main` | `traefik` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/traefik/values.yaml

[charts/traefik/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/traefik/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `image.pullPolicy` | `IfNotPresent` |
| `deployment.enabled` | `True` |
| `deployment.replicas` | `1` |
| `podDisruptionBudget.enabled` | `False` |
| `ingressClass.enabled` | `False` |
| `experimental.fastProxy.enabled` | `False` |
| `experimental.kubernetesGateway.enabled` | `False` |
| `gateway.enabled` | `False` |
| `gateway.listeners.web.port` | `8000` |
| `gatewayClass.enabled` | `False` |
| `ingressRoute.dashboard.enabled` | `False` |
| `ingressRoute.healthcheck.enabled` | `False` |
| `updateStrategy.type` | `RollingUpdate` |
| `providers.kubernetesCRD.enabled` | `False` |
| `providers.kubernetesIngress.enabled` | `False` |
| `providers.kubernetesIngress.allowExternalNameServices` | `False` |
| `providers.kubernetesIngress.allowEmptyServices` | `True` |
| `providers.kubernetesIngress.disableIngressClassLookup` | `False` |
| `providers.kubernetesIngress.publishedService.enabled` | `True` |
| `providers.kubernetesIngress.nativeLBByDefault` | `False` |
| `providers.kubernetesIngress.strictPrefixMatching` | `False` |
| `providers.kubernetesGateway.enabled` | `True` |
| `providers.kubernetesGateway.statusAddress.service.enabled` | `True` |
| `providers.file.enabled` | `False` |
| `providers.kubernetesIngressNGINX.enabled` | `False` |
| `providers.kubernetesIngressNGINX.publishService.enabled` | `False` |
| `providers.kubernetesIngressNGINX.modsec.enabled` | `False` |
| `providers.knative.enabled` | `False` |
| `log.otlp.enabled` | `False` |
| `log.otlp.http.enabled` | `False` |
| `log.otlp.grpc.enabled` | `False` |
| `accessLog.enabled` | `True` |
| `accessLog.otlp.enabled` | `False` |
| `accessLog.otlp.http.enabled` | `False` |
| `accessLog.otlp.grpc.enabled` | `False` |
| `metrics.addInternals` | `False` |
| `metrics.prometheus.entryPoint` | `metrics` |
| `metrics.prometheus.manualRouting` | `False` |
| `metrics.prometheus.service.enabled` | `False` |
| `metrics.prometheus.serviceMonitor.enabled` | `False` |
| `metrics.prometheus.serviceMonitor.apiVersion` | `monitoring.coreos.com/v1` |
| `metrics.prometheus.serviceMonitor.honorLabels` | `False` |
| `metrics.prometheus.serviceMonitor.honorTimestamps` | `False` |
| `metrics.prometheus.serviceMonitor.enableHttp2` | `False` |
| `metrics.prometheus.serviceMonitor.followRedirects` | `False` |
| `metrics.prometheus.prometheusRule.enabled` | `False` |
| `metrics.prometheus.prometheusRule.apiVersion` | `monitoring.coreos.com/v1` |
| `metrics.otlp.enabled` | `False` |
| `metrics.otlp.http.enabled` | `False` |
| `metrics.otlp.grpc.enabled` | `False` |
| `metrics.otlp.grpc.insecure` | `False` |
| `ocsp.enabled` | `False` |
| `tracing.otlp.enabled` | `False` |
| `tracing.otlp.http.enabled` | `False` |
| `tracing.otlp.grpc.enabled` | `False` |
| `global.azure.enabled` | `False` |
| `ports.traefik.port` | `8080` |
| `ports.web.port` | `80` |
| `ports.websecure.port` | `443` |
| `ports.websecure.http.tls.enabled` | `True` |
| `ports.websecure.http3.enabled` | `False` |
| `ports.metrics.port` | `9100` |
| `ports.metrics.expose.default` | `False` |
| `ports.metrics.exposedPort` | `9100` |
| `ports.metrics.protocol` | `TCP` |
| `service.enabled` | `True` |
| `service.single` | `True` |
| `service.annotations.metallb.io/loadBalancerIPs` | `[private address]` |
| `service.annotations.metallb.io/allow-shared-ip` | `homelab-gateway` |
| `service.spec.type` | `LoadBalancer` |
| `autoscaling.enabled` | `False` |
| `autoscaling.scaleTargetRef.apiVersion` | `apps/v1` |
| `persistence.enabled` | `False` |
| `persistence.name` | `data` |
| `persistence.accessMode` | `ReadWriteOnce` |
| `persistence.size` | `128Mi` |
| `persistence.path` | `/data` |
| `rbac.enabled` | `True` |
| `securityContext.allowPrivilegeEscalation` | `False` |
| `securityContext.capabilities.drop[0]` | `ALL` |
| `securityContext.readOnlyRootFilesystem` | `True` |
| `podSecurityContext.runAsGroup` | `65532` |
| `podSecurityContext.runAsNonRoot` | `True` |
| `podSecurityContext.runAsUser` | `65532` |
| `podSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `hub.apimanagement.enabled` | `False` |
| `hub.apimanagement.admission.secretName` | `hub-agent-cert` |
| `hub.mcpgateway.enabled` | `False` |
| `hub.aigateway.enabled` | `False` |
| `hub.providers.consulCatalogEnterprise.enabled` | `False` |
| `hub.providers.microcks.enabled` | `False` |
| `hub.providers.multicluster.enabled` | `False` |
| `hub.providers.nutanixPrismCentral.enabled` | `False` |
| `hub.tracing.additionalTraceHeaders.enabled` | `False` |
| `oci_meta.enabled` | `False` |
| `enabled` | `True` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `accessLog.otlp.enabled`
- `accessLog.otlp.grpc.enabled`
- `accessLog.otlp.http.enabled`
- `autoscaling.enabled`
- `experimental.fastProxy.enabled`
- `experimental.kubernetesGateway.enabled`
- `gateway.enabled`
- `gatewayClass.enabled`
- `global.azure.enabled`
- `hub.aigateway.enabled`
- `hub.apimanagement.enabled`
- `hub.mcpgateway.enabled`
- `hub.providers.consulCatalogEnterprise.enabled`
- `hub.providers.microcks.enabled`
- `hub.providers.multicluster.enabled`
- `hub.providers.nutanixPrismCentral.enabled`
- `hub.tracing.additionalTraceHeaders.enabled`
- `ingressClass.enabled`
- `ingressRoute.dashboard.enabled`
- `ingressRoute.healthcheck.enabled`
- `log.otlp.enabled`
- `log.otlp.grpc.enabled`
- `log.otlp.http.enabled`
- `metrics.otlp.enabled`
- `metrics.otlp.grpc.enabled`
- `metrics.otlp.http.enabled`
- `metrics.prometheus.prometheusRule.enabled`
- `metrics.prometheus.service.enabled`
- `metrics.prometheus.serviceMonitor.enabled`
- `oci_meta.enabled`
- `ocsp.enabled`
- `persistence.enabled`
- `podDisruptionBudget.enabled`
- `ports.websecure.http3.enabled`
- `providers.file.enabled`
- `providers.knative.enabled`
- `providers.kubernetesCRD.enabled`
- `providers.kubernetesIngress.enabled`
- `providers.kubernetesIngressNGINX.enabled`
- `providers.kubernetesIngressNGINX.modsec.enabled`
- `providers.kubernetesIngressNGINX.publishService.enabled`
- `tracing.otlp.enabled`
- `tracing.otlp.grpc.enabled`
- `tracing.otlp.http.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `affinity`
- `autoscaling.behavior`
- `autoscaling.maxReplicas`
- `autoscaling.metrics`
- `autoscaling.minReplicas`
- `ingressClass.name`
- `ingressRoute.dashboard.annotations`
- `ingressRoute.dashboard.labels`
- `ingressRoute.dashboard.middlewares`
- `ingressRoute.dashboard.tls`
- `ingressRoute.healthcheck.annotations`
- `ingressRoute.healthcheck.labels`
- `ingressRoute.healthcheck.middlewares`
- `ingressRoute.healthcheck.tls`
- `nodeSelector`
- `persistence.existingClaim`
- `providers.kubernetesCRD.ingressClass`
- `providers.kubernetesIngress.crossProviderNamespaces`
- `providers.kubernetesIngress.ingressClass`
- `providers.kubernetesIngress.ingressEndpoint.hostname`
- `providers.kubernetesIngress.ingressEndpoint.ip`
- `providers.kubernetesIngress.labelSelector`
- `providers.kubernetesIngress.namespaces`
- `providers.kubernetesIngress.publishedService.pathOverride`
- `providers.kubernetesIngressNGINX.allowCrossNamespaceResources`
- `providers.kubernetesIngressNGINX.allowSnippetAnnotations`
- `providers.kubernetesIngressNGINX.certAuthFilePath`
- `providers.kubernetesIngressNGINX.clientBodyBufferSize`
- `providers.kubernetesIngressNGINX.customHTTPErrors`
- `providers.kubernetesIngressNGINX.defaultBackendService`
- `providers.kubernetesIngressNGINX.endpoint`
- `providers.kubernetesIngressNGINX.globalAllowedResponseHeaders`
- `providers.kubernetesIngressNGINX.globalAuthUrl`
- `providers.kubernetesIngressNGINX.ipAllowListStrategy.excludedIPS`
- `providers.kubernetesIngressNGINX.modsec.snippet`
- `providers.kubernetesIngressNGINX.proxyBodySize`
- `providers.kubernetesIngressNGINX.proxyBufferSize`
- `providers.kubernetesIngressNGINX.proxyBuffering`
- `providers.kubernetesIngressNGINX.proxyBuffersNumber`
- `providers.kubernetesIngressNGINX.proxyConnectTimeout`
- `providers.kubernetesIngressNGINX.proxyNextUpstream`
- `providers.kubernetesIngressNGINX.proxyNextUpstreamTimeout`
- `providers.kubernetesIngressNGINX.proxyNextUpstreamTries`
- `providers.kubernetesIngressNGINX.proxyReadTimeout`
- `providers.kubernetesIngressNGINX.proxyRequestBuffering`
- `providers.kubernetesIngressNGINX.proxySendTimeout`
- `providers.kubernetesIngressNGINX.publishService.pathOverride`
- `providers.kubernetesIngressNGINX.publishStatusAddress`
- `providers.kubernetesIngressNGINX.strictValidatePathType`
- `providers.kubernetesIngressNGINX.throttleDuration`
- `providers.kubernetesIngressNGINX.token`
- `providers.kubernetesIngressNGINX.upstreamKeepaliveTimeout`
- `providers.kubernetesIngressNGINX.watchNamespace`
- `providers.kubernetesIngressNGINX.watchNamespaceSelector`
- `resources`
- `tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| GatewayClass | `traefik` | Controller: traefik.io/gateway-controller | [manifests/traefik/traefik-gateway-class.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/traefik/traefik-gateway-class.yaml) |
| Gateway | `traefik-gateway` | GatewayClass: traefik; listener protocols: HTTP, HTTPS | [manifests/traefik/traefik-gateway.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/traefik/traefik-gateway.yaml) |
| HTTPRoute | `traefik-dashboard` | Gateway: /traefik-gateway; Backends: api@internal:; Hosts: traefik.k8s.harish2k01.xyz | [manifests/traefik/traefik-route-dashboard.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/traefik/traefik-route-dashboard.yaml) |

## Operations

```sh
argocd app get traefik
argocd app diff traefik
kubectl -n traefik get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
