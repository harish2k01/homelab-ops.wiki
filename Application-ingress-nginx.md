# ingress-nginx

The declared NGINX ingress controller. Its Ingress API configuration is separate from Traefik Gateway API routes.

**Use:** In use.  
**Namespace:** `ingress-nginx`. **Argo CD project:** `default`.

Application definition: [argocd-apps/ingress-nginx.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/ingress-nginx.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://kubernetes.github.io/ingress-nginx | `chart=ingress-nginx` | `4.15.1` | `ingress-nginx` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `ingress-nginx` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/ingress-nginx/values.yaml

[charts/ingress-nginx/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/ingress-nginx/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `global.image.registry` | `registry.k8s.io` |
| `controller.image.chroot` | `False` |
| `controller.image.image` | `ingress-nginx/controller` |
| `controller.image.tag` | `v1.15.1` |
| `controller.image.digest` | `sha256:594ceea76b01c592858f803f9ff4d2cb40542cae2060410b2c95f75907d659e1` |
| `controller.image.digestChroot` | `sha256:af31d00c9d82c612896b380a9003bd36843b7647b98e4588251c66325317bc72` |
| `controller.image.pullPolicy` | `IfNotPresent` |
| `controller.image.runAsNonRoot` | `True` |
| `controller.image.runAsUser` | `101` |
| `controller.image.runAsGroup` | `82` |
| `controller.image.allowPrivilegeEscalation` | `False` |
| `controller.image.seccompProfile.type` | `RuntimeDefault` |
| `controller.image.readOnlyRootFilesystem` | `False` |
| `controller.hostPort.enabled` | `False` |
| `controller.networkPolicy.enabled` | `False` |
| `controller.ingressClassResource.enabled` | `True` |
| `controller.publishService.enabled` | `True` |
| `controller.scope.enabled` | `False` |
| `controller.nodeSelector.kubernetes.io/os` | `linux` |
| `controller.livenessProbe.httpGet.path` | `/healthz` |
| `controller.livenessProbe.httpGet.port` | `10254` |
| `controller.readinessProbe.httpGet.path` | `/healthz` |
| `controller.readinessProbe.httpGet.port` | `10254` |
| `controller.replicaCount` | `1` |
| `controller.resources.limits.cpu` | `100m` |
| `controller.resources.limits.memory` | `90Mi` |
| `controller.resources.requests.cpu` | `100m` |
| `controller.resources.requests.memory` | `90Mi` |
| `controller.autoscaling.enabled` | `False` |
| `controller.keda.apiVersion` | `keda.sh/v1alpha1` |
| `controller.keda.enabled` | `False` |
| `controller.service.enabled` | `True` |
| `controller.service.external.enabled` | `True` |
| `controller.service.type` | `LoadBalancer` |
| `controller.service.loadBalancerIP` | `[private address]` |
| `controller.service.ipFamilyPolicy` | `SingleStack` |
| `controller.service.ipFamilies[0]` | `IPv4` |
| `controller.service.enableHttp` | `True` |
| `controller.service.enableHttps` | `True` |
| `controller.service.ports.http` | `80` |
| `controller.service.ports.https` | `443` |
| `controller.service.targetPorts.http` | `http` |
| `controller.service.targetPorts.https` | `https` |
| `controller.service.appProtocol` | `True` |
| `controller.service.internal.enabled` | `False` |
| `controller.service.internal.ipFamilyPolicy` | `SingleStack` |
| `controller.service.internal.ipFamilies[0]` | `IPv4` |
| `controller.service.internal.appProtocol` | `True` |
| `controller.admissionWebhooks.enabled` | `True` |
| `controller.admissionWebhooks.port` | `8443` |
| `controller.admissionWebhooks.service.servicePort` | `443` |
| `controller.admissionWebhooks.service.type` | `ClusterIP` |
| `controller.admissionWebhooks.createSecretJob.securityContext.runAsNonRoot` | `True` |
| `controller.admissionWebhooks.createSecretJob.securityContext.runAsUser` | `65532` |
| `controller.admissionWebhooks.createSecretJob.securityContext.runAsGroup` | `65532` |
| `controller.admissionWebhooks.createSecretJob.securityContext.allowPrivilegeEscalation` | `False` |
| `controller.admissionWebhooks.createSecretJob.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `controller.admissionWebhooks.createSecretJob.securityContext.capabilities.drop[0]` | `ALL` |
| `controller.admissionWebhooks.createSecretJob.securityContext.readOnlyRootFilesystem` | `True` |
| `controller.admissionWebhooks.createSecretJob.resources.limits.cpu` | `10m` |
| `controller.admissionWebhooks.createSecretJob.resources.limits.memory` | `20Mi` |
| `controller.admissionWebhooks.createSecretJob.resources.requests.cpu` | `10m` |
| `controller.admissionWebhooks.createSecretJob.resources.requests.memory` | `20Mi` |
| `controller.admissionWebhooks.patchWebhookJob.securityContext.runAsNonRoot` | `True` |
| `controller.admissionWebhooks.patchWebhookJob.securityContext.runAsUser` | `65532` |
| `controller.admissionWebhooks.patchWebhookJob.securityContext.runAsGroup` | `65532` |
| `controller.admissionWebhooks.patchWebhookJob.securityContext.allowPrivilegeEscalation` | `False` |
| `controller.admissionWebhooks.patchWebhookJob.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `controller.admissionWebhooks.patchWebhookJob.securityContext.capabilities.drop[0]` | `ALL` |
| `controller.admissionWebhooks.patchWebhookJob.securityContext.readOnlyRootFilesystem` | `True` |
| `controller.admissionWebhooks.patch.enabled` | `True` |
| `controller.admissionWebhooks.patch.image.image` | `ingress-nginx/kube-webhook-certgen` |
| `controller.admissionWebhooks.patch.image.tag` | `v1.6.9` |
| `controller.admissionWebhooks.patch.image.digest` | `sha256:01038e7de14b78d702d2849c3aad72fd25903c4765af63cf16aa3398f5d5f2dd` |
| `controller.admissionWebhooks.patch.image.pullPolicy` | `IfNotPresent` |
| `controller.admissionWebhooks.patch.networkPolicy.enabled` | `False` |
| `controller.admissionWebhooks.patch.nodeSelector.kubernetes.io/os` | `linux` |
| `controller.admissionWebhooks.certManager.enabled` | `False` |
| `controller.metrics.port` | `10254` |
| `controller.metrics.portName` | `metrics` |
| `controller.metrics.enabled` | `False` |
| `controller.metrics.service.enabled` | `True` |
| `controller.metrics.service.servicePort` | `10254` |
| `controller.metrics.service.type` | `ClusterIP` |
| `controller.metrics.serviceMonitor.enabled` | `False` |
| `controller.metrics.serviceMonitor.scrapeInterval` | `30s` |
| `controller.metrics.serviceMonitor.labelLimit` | `0` |
| `controller.metrics.serviceMonitor.labelNameLengthLimit` | `0` |
| `controller.metrics.serviceMonitor.labelValueLengthLimit` | `0` |
| `controller.metrics.serviceMonitor.sampleLimit` | `0` |
| `controller.metrics.serviceMonitor.targetLimit` | `0` |
| `controller.metrics.prometheusRule.enabled` | `False` |
| `defaultBackend.enabled` | `False` |
| `defaultBackend.image.image` | `defaultbackend-amd64` |
| `defaultBackend.image.tag` | `1.5` |
| `defaultBackend.image.pullPolicy` | `IfNotPresent` |
| `defaultBackend.image.runAsNonRoot` | `True` |
| `defaultBackend.image.runAsUser` | `65534` |
| `defaultBackend.image.runAsGroup` | `65534` |
| `defaultBackend.image.allowPrivilegeEscalation` | `False` |
| `defaultBackend.image.seccompProfile.type` | `RuntimeDefault` |
| `defaultBackend.image.readOnlyRootFilesystem` | `True` |
| `defaultBackend.port` | `8080` |
| `defaultBackend.nodeSelector.kubernetes.io/os` | `linux` |
| `defaultBackend.replicaCount` | `1` |
| `defaultBackend.resources.limits.cpu` | `10m` |
| `defaultBackend.resources.limits.memory` | `20Mi` |
| `defaultBackend.resources.requests.cpu` | `10m` |
| `defaultBackend.resources.requests.memory` | `20Mi` |
| `defaultBackend.autoscaling.enabled` | `False` |
| `defaultBackend.networkPolicy.enabled` | `False` |
| `defaultBackend.service.servicePort` | `80` |
| `defaultBackend.service.type` | `ClusterIP` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `controller.admissionWebhooks.certManager.enabled`
- `controller.admissionWebhooks.patch.networkPolicy.enabled`
- `controller.autoscaling.enabled`
- `controller.hostPort.enabled`
- `controller.keda.enabled`
- `controller.metrics.enabled`
- `controller.metrics.prometheusRule.enabled`
- `controller.metrics.serviceMonitor.enabled`
- `controller.networkPolicy.enabled`
- `controller.scope.enabled`
- `controller.service.internal.enabled`
- `defaultBackend.autoscaling.enabled`
- `defaultBackend.enabled`
- `defaultBackend.networkPolicy.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `controller.admissionWebhooks.patch.tolerations`
- `controller.admissionWebhooks.patchWebhookJob.resources`
- `controller.affinity`
- `controller.autoscaling.annotations`
- `controller.autoscaling.behavior`
- `controller.autoscalingTemplate`
- `controller.ingressClassResource.aliases`
- `controller.ingressClassResource.annotations`
- `controller.ingressClassResource.parameters`
- `controller.service.internal.sessionAffinity`
- `controller.service.sessionAffinity`
- `controller.tolerations`
- `defaultBackend.affinity`
- `defaultBackend.autoscaling.annotations`
- `defaultBackend.tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get ingress-nginx
argocd app diff ingress-nginx
kubectl -n ingress-nginx get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
