# robusta

Monitoring and alert enrichment/integration component configured alongside the Prometheus stack.

**Use:** In use.  
**Namespace:** `monitoring`. **Argo CD project:** `default`.

Application definition: [argocd-apps/robusta.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/robusta.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://robusta-charts.storage.googleapis.com | `chart=robusta` | `0.37.0` | `robusta` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `robusta` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/robusta/values.yaml

[charts/robusta/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/robusta/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `sinksConfig[0].discord_sink.url` | `{{ env.DISCORD_WEBHOOK_URL }}` |
| `builtinPlaybooks[6].actions[1].external_video_enricher.url` | `https://bit.ly/overcommit-cpu` |
| `builtinPlaybooks[7].actions[1].external_video_enricher.url` | `https://bit.ly/memory-overcommit` |
| `image.registry` | `robustadev` |
| `kubewatch.resources.requests.cpu` | `10m` |
| `kubewatch.resources.requests.memory` | `256Mi` |
| `kubewatch.config.resource.namespace` | `False` |
| `kubewatch.securityContext.container.allowPrivilegeEscalation` | `False` |
| `kubewatch.securityContext.container.privileged` | `False` |
| `kubewatch.securityContext.container.readOnlyRootFilesystem` | `False` |
| `kubewatch.securityContext.container.runAsUser` | `1000` |
| `kubewatch.serviceMonitor.path` | `/metrics` |
| `grafanaRenderer.resources.requests.cpu` | `100m` |
| `grafanaRenderer.resources.requests.memory` | `512Mi` |
| `grafanaRenderer.securityContext.container.privileged` | `False` |
| `runner.resources.requests.cpu` | `50m` |
| `runner.resources.requests.memory` | `512Mi` |
| `runner.additional_env_vars[0].valueFrom.secretKeyRef.name` | `alertmanager-discord` |
| `runner.additional_env_vars[0].valueFrom.secretKeyRef.key` | `discord-webhook-url` |
| `runner.serviceMonitor.path` | `/metrics` |
| `runner.securityContext.container.allowPrivilegeEscalation` | `False` |
| `runner.securityContext.container.privileged` | `False` |
| `runner.securityContext.container.readOnlyRootFilesystem` | `False` |
| `kube-prometheus-stack.alertmanager.config.receivers[1].webhook_configs[0].url` | `http://robusta-runner.{{ .Release.Namespace }}.svc.{{ .Values.global.clusterDomain }}/api/alerts` |
| `kube-prometheus-stack.alertmanager.alertmanagerSpec.resources.requests.cpu` | `50m` |
| `kube-prometheus-stack.alertmanager.alertmanagerSpec.resources.requests.memory` | `128Mi` |
| `kube-prometheus-stack.alertmanager.alertmanagerSpec.resources.limits.memory` | `128Mi` |
| `kube-prometheus-stack.alertmanager.alertmanagerSpec.storage.volumeClaimTemplate.spec.resources.requests.storage` | `10Gi` |
| `kube-prometheus-stack.kubeProxy.enabled` | `False` |
| `kube-prometheus-stack.prometheus.prometheusSpec.resources.requests.cpu` | `50m` |
| `kube-prometheus-stack.prometheus.prometheusSpec.resources.requests.memory` | `2Gi` |
| `kube-prometheus-stack.prometheus.prometheusSpec.resources.limits.memory` | `2Gi` |
| `kube-prometheus-stack.prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage` | `100Gi` |
| `kube-prometheus-stack.prometheus-node-exporter.service.port` | `9104` |
| `kube-prometheus-stack.prometheus-node-exporter.service.targetPort` | `9104` |
| `kube-prometheus-stack.prometheus-node-exporter.resources.requests.cpu` | `50m` |
| `kube-prometheus-stack.prometheus-node-exporter.resources.requests.memory` | `50Mi` |
| `kube-prometheus-stack.prometheus-node-exporter.resources.limits.memory` | `50Mi` |
| `kube-prometheus-stack.prometheusOperator.resources.requests.cpu` | `100m` |
| `kube-prometheus-stack.prometheusOperator.prometheusConfigReloader.resources.limits.cpu` | `0` |
| `kube-prometheus-stack.kube-state-metrics.resources.requests.cpu` | `10m` |
| `kube-prometheus-stack.kube-state-metrics.resources.requests.memory` | `256Mi` |
| `kube-prometheus-stack.kube-state-metrics.resources.limits.memory` | `256Mi` |
| `openshift.enabled` | `False` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `kube-prometheus-stack.kubeProxy.enabled`
- `openshift.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `builtinPlaybooks[14].actions[0].node_allocatable_resources_enricher`
- `grafanaRenderer.resources.limits.cpu`
- `kubewatch.nodeSelector`
- `kubewatch.resources.limits.cpu`
- `kubewatch.tolerations`
- `runner.nodeSelector`
- `runner.resources.limits.cpu`
- `runner.tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get robusta
argocd app diff robusta
kubectl -n monitoring get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
