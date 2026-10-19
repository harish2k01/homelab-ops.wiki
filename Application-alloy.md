# alloy

Collects and forwards telemetry from Kubernetes to the observability backends.

**Use:** In use.  
**Namespace:** `monitoring`. **Argo CD project:** `default`.

Application definition: [argocd-apps/alloy.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/alloy.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://grafana.github.io/helm-charts | `chart=alloy` | `1.11.0` | `alloy` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `alloy` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/alloy/values.yaml

[charts/alloy/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/alloy/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `alloy.clustering.enabled` | `False` |
| `alloy.resources.requests.cpu` | `50m` |
| `alloy.resources.requests.memory` | `128Mi` |
| `alloy.resources.limits.cpu` | `250m` |
| `alloy.resources.limits.memory` | `256Mi` |
| `image.registry` | `docker.io` |
| `image.repository` | `grafana/alloy` |
| `image.pullPolicy` | `IfNotPresent` |
| `configReloader.enabled` | `True` |
| `configReloader.image.registry` | `quay.io` |
| `configReloader.image.repository` | `prometheus-operator/prometheus-config-reloader` |
| `configReloader.image.tag` | `v0.91.0@sha256:7d9e4eea5f1139e602508871f422b0116c60e87c662f3dcd234d5ab60cd0d8c1` |
| `configReloader.image.pullPolicy` | `IfNotPresent` |
| `configReloader.resources.requests.cpu` | `10m` |
| `configReloader.resources.requests.memory` | `50Mi` |
| `controller.type` | `daemonset` |
| `controller.replicas` | `1` |
| `controller.podDisruptionBudget.enabled` | `False` |
| `controller.autoscaling.enabled` | `False` |
| `controller.autoscaling.horizontal.enabled` | `False` |
| `controller.autoscaling.vertical.enabled` | `False` |
| `networkPolicy.enabled` | `False` |
| `service.enabled` | `True` |
| `service.type` | `ClusterIP` |
| `service.nodePort` | `31128` |
| `service.internalTrafficPolicy` | `Cluster` |
| `service.externalTrafficPolicy` | `Cluster` |
| `serviceMonitor.enabled` | `False` |
| `ingress.enabled` | `False` |
| `ingress.path` | `/` |
| `ingress.faroPort` | `12347` |
| `ingress.pathType` | `Prefix` |
| `ingress.hosts[0]` | `chart-example.local` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `alloy.clustering.enabled`
- `controller.autoscaling.enabled`
- `controller.autoscaling.horizontal.enabled`
- `controller.autoscaling.vertical.enabled`
- `controller.podDisruptionBudget.enabled`
- `ingress.enabled`
- `networkPolicy.enabled`
- `serviceMonitor.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `controller.affinity`
- `controller.autoscaling.horizontal.scaleDown.policies`
- `controller.autoscaling.horizontal.scaleUp.policies`
- `controller.autoscaling.scaleDown.policies`
- `controller.autoscaling.scaleUp.policies`
- `controller.autoscaling.vertical.recommenders`
- `controller.autoscaling.vertical.resourcePolicy.containerPolicies[0].maxAllowed`
- `controller.autoscaling.vertical.resourcePolicy.containerPolicies[0].minAllowed`
- `controller.autoscaling.vertical.updatePolicy`
- `controller.nodeSelector`
- `controller.tolerations`
- `ingress.annotations`
- `ingress.extraPaths`
- `ingress.labels`
- `ingress.tls`
- `networkPolicy.ingress[0]`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get alloy
argocd app diff alloy
kubectl -n monitoring get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
