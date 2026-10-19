# metallb

Allocates service LoadBalancer addresses and advertises the configured ingress pool using Layer 2 advertisements.

**Use:** In use.  
**Namespace:** `metallb-system`. **Argo CD project:** `default`.

Application definition: [argocd-apps/metallb.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/metallb.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://metallb.github.io/metallb | `chart=metallb` | `0.16.1` | `metallb` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `metallb` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/metallb` | `main` | `metallb` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/metallb/values.yaml

[charts/metallb/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/metallb/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `prometheus.podMonitor.enabled` | `False` |
| `prometheus.serviceMonitor.enabled` | `False` |
| `prometheus.serviceMonitor.speaker.tlsConfig.insecureSkipVerify` | `True` |
| `prometheus.serviceMonitor.controller.tlsConfig.insecureSkipVerify` | `True` |
| `prometheus.serviceMonitor.jobLabel` | `app.kubernetes.io/name` |
| `prometheus.prometheusRule.enabled` | `False` |
| `prometheus.prometheusRule.staleConfig.enabled` | `True` |
| `prometheus.prometheusRule.configNotLoaded.enabled` | `True` |
| `prometheus.prometheusRule.addressPoolExhausted.enabled` | `True` |
| `prometheus.prometheusRule.addressPoolUsage.enabled` | `True` |
| `prometheus.prometheusRule.bgpSessionDown.enabled` | `True` |
| `controller.enabled` | `True` |
| `controller.image.repository` | `quay.io/metallb/controller` |
| `controller.strategy.type` | `RollingUpdate` |
| `controller.securityContext.runAsNonRoot` | `True` |
| `controller.securityContext.runAsUser` | `65534` |
| `controller.securityContext.fsGroup` | `65534` |
| `controller.livenessProbe.enabled` | `True` |
| `controller.livenessProbe.port` | `17472` |
| `controller.readinessProbe.enabled` | `True` |
| `controller.readinessProbe.port` | `17472` |
| `speaker.enabled` | `True` |
| `speaker.memberlist.enabled` | `True` |
| `speaker.excludeInterfaces.enabled` | `True` |
| `speaker.image.repository` | `quay.io/metallb/speaker` |
| `speaker.updateStrategy.type` | `RollingUpdate` |
| `speaker.livenessProbe.enabled` | `True` |
| `speaker.livenessProbe.port` | `17472` |
| `speaker.readinessProbe.enabled` | `True` |
| `speaker.readinessProbe.port` | `17472` |
| `speaker.startupProbe.enabled` | `True` |
| `speaker.frr.enabled` | `False` |
| `speaker.frr.image.repository` | `quay.io/frrouting/frr` |
| `speaker.frr.image.tag` | `10.5.3` |
| `crds.enabled` | `True` |
| `frrk8s.enabled` | `True` |
| `frr-k8s.prometheus.serviceMonitor.enabled` | `False` |
| `networkpolicies.enabled` | `False` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `frr-k8s.prometheus.serviceMonitor.enabled`
- `networkpolicies.enabled`
- `prometheus.podMonitor.enabled`
- `prometheus.prometheusRule.enabled`
- `prometheus.serviceMonitor.enabled`
- `speaker.frr.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `controller.affinity`
- `controller.nodeSelector`
- `controller.resources`
- `controller.tolerations`
- `speaker.affinity`
- `speaker.frr.resources`
- `speaker.frrMetrics.resources`
- `speaker.initContainers.cpFrrFiles.resources`
- `speaker.initContainers.cpMetrics.resources`
- `speaker.initContainers.cpReloader.resources`
- `speaker.nodeSelector`
- `speaker.reloader.resources`
- `speaker.resources`
- `speaker.tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| IPAddressPool | `ingress-pool` | LoadBalancer address pool; allocation range omitted. | [manifests/metallb/metallb-config.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/metallb/metallb-config.yaml) |
| L2Advertisement | `ingress-l2adv` | Layer-2 advertisement of pools:  | [manifests/metallb/metallb-config.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/metallb/metallb-config.yaml) |

## Operations

```sh
argocd app get metallb
argocd app diff metallb
kubectl -n metallb-system get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
