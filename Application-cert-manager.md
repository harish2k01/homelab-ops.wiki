# cert-manager

Issues and renews TLS certificates; the supporting manifests connect DNS-01 issuance to Cloudflare.

**Use:** In use.  
**Namespace:** `cert-manager`. **Argo CD project:** `default`.

Application definition: [argocd-apps/cert-manager.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/cert-manager.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://charts.jetstack.io | `chart=cert-manager` | `v1.21.1` | `cert-manager` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `cert-manager` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/cert-manager` | `main` | `cert-manager` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/cert-manager/values.yaml

[charts/cert-manager/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/cert-manager/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `global.podSecurityPolicy.enabled` | `False` |
| `global.leaderElection.namespace` | `kube-system` |
| `crds.enabled` | `True` |
| `replicaCount` | `1` |
| `podDisruptionBudget.enabled` | `False` |
| `image.name` | `cert-manager-controller` |
| `image.pullPolicy` | `IfNotPresent` |
| `securityContext.runAsNonRoot` | `True` |
| `securityContext.seccompProfile.type` | `RuntimeDefault` |
| `containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `nodeSelector.kubernetes.io/os` | `linux` |
| `networkPolicy.enabled` | `False` |
| `networkPolicy.ingress[0].ports[0].port` | `http-metrics` |
| `networkPolicy.ingress[0].ports[1].port` | `http-healthz` |
| `networkPolicy.egress[0].ports[0].port` | `80` |
| `networkPolicy.egress[0].ports[1].port` | `443` |
| `networkPolicy.egress[0].ports[2].port` | `53` |
| `networkPolicy.egress[0].ports[3].port` | `53` |
| `networkPolicy.egress[0].ports[4].port` | `6443` |
| `livenessProbe.enabled` | `True` |
| `prometheus.enabled` | `True` |
| `prometheus.servicemonitor.enabled` | `True` |
| `prometheus.servicemonitor.prometheusInstance` | `default` |
| `prometheus.servicemonitor.interval` | `60s` |
| `prometheus.servicemonitor.scrapeTimeout` | `30s` |
| `prometheus.servicemonitor.labels.release` | `kube-prometheus-stack` |
| `prometheus.servicemonitor.honorLabels` | `False` |
| `prometheus.podmonitor.enabled` | `False` |
| `prometheus.podmonitor.interval` | `60s` |
| `webhook.replicaCount` | `1` |
| `webhook.securityContext.runAsNonRoot` | `True` |
| `webhook.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `webhook.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `webhook.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `webhook.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `webhook.podDisruptionBudget.enabled` | `False` |
| `webhook.nodeSelector.kubernetes.io/os` | `linux` |
| `webhook.image.name` | `cert-manager-webhook` |
| `webhook.image.pullPolicy` | `IfNotPresent` |
| `webhook.networkPolicy.enabled` | `False` |
| `webhook.networkPolicy.ingress[0].ports[0].port` | `https` |
| `webhook.networkPolicy.ingress[0].ports[1].port` | `healthcheck` |
| `webhook.networkPolicy.ingress[0].ports[2].port` | `http-metrics` |
| `webhook.networkPolicy.egress[0].ports[0].port` | `80` |
| `webhook.networkPolicy.egress[0].ports[1].port` | `443` |
| `webhook.networkPolicy.egress[0].ports[2].port` | `53` |
| `webhook.networkPolicy.egress[0].ports[3].port` | `53` |
| `webhook.networkPolicy.egress[0].ports[4].port` | `6443` |
| `cainjector.enabled` | `True` |
| `cainjector.replicaCount` | `1` |
| `cainjector.securityContext.runAsNonRoot` | `True` |
| `cainjector.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `cainjector.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `cainjector.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `cainjector.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `cainjector.networkPolicy.enabled` | `False` |
| `cainjector.networkPolicy.ingress[0].ports[0].port` | `http-metrics` |
| `cainjector.networkPolicy.egress[0].ports[0].port` | `80` |
| `cainjector.networkPolicy.egress[0].ports[1].port` | `443` |
| `cainjector.networkPolicy.egress[0].ports[2].port` | `53` |
| `cainjector.networkPolicy.egress[0].ports[3].port` | `53` |
| `cainjector.networkPolicy.egress[0].ports[4].port` | `6443` |
| `cainjector.podDisruptionBudget.enabled` | `False` |
| `cainjector.nodeSelector.kubernetes.io/os` | `linux` |
| `cainjector.image.name` | `cert-manager-cainjector` |
| `cainjector.image.pullPolicy` | `IfNotPresent` |
| `acmesolver.image.name` | `cert-manager-acmesolver` |
| `acmesolver.image.pullPolicy` | `IfNotPresent` |
| `startupapicheck.enabled` | `True` |
| `startupapicheck.securityContext.runAsNonRoot` | `True` |
| `startupapicheck.securityContext.seccompProfile.type` | `RuntimeDefault` |
| `startupapicheck.containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `startupapicheck.containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `startupapicheck.containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `startupapicheck.nodeSelector.kubernetes.io/os` | `linux` |
| `startupapicheck.image.name` | `cert-manager-startupapicheck` |
| `startupapicheck.image.pullPolicy` | `IfNotPresent` |
| `enabled` | `True` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `cainjector.networkPolicy.enabled`
- `cainjector.podDisruptionBudget.enabled`
- `global.podSecurityPolicy.enabled`
- `networkPolicy.enabled`
- `podDisruptionBudget.enabled`
- `prometheus.podmonitor.enabled`
- `webhook.networkPolicy.enabled`
- `webhook.podDisruptionBudget.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `affinity`
- `cainjector.affinity`
- `cainjector.resources`
- `cainjector.tolerations`
- `global.nodeSelector`
- `ingressShim`
- `resources`
- `startupapicheck.affinity`
- `startupapicheck.resources`
- `startupapicheck.tolerations`
- `tolerations`
- `webhook.affinity`
- `webhook.resources`
- `webhook.tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| SealedSecret | `cloudflare-api-token-secret` | Encrypted credential delivery; payload omitted. | [manifests/cert-manager/cloudflare-api-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/cert-manager/cloudflare-api-secret.yaml) |
| Certificate | `wildcard-k8s` | TLS Secret: wildcard-k8s-tls; issuer: letsencrypt-cloudflare | [manifests/cert-manager/k8s-wildcard-cert.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/cert-manager/k8s-wildcard-cert.yaml) |
| ClusterIssuer | `letsencrypt-cloudflare` | ACME issuer with DNS-01 solver configuration and Secret-supplied provider credentials. | [manifests/cert-manager/lets-encrypt-clusterissuer.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/cert-manager/lets-encrypt-clusterissuer.yaml) |

## Operations

```sh
argocd app get cert-manager
argocd app diff cert-manager
kubectl -n cert-manager get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
