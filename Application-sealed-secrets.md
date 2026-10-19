# sealed-secrets

Decrypts cluster-bound SealedSecret resources into Kubernetes Secrets used by workloads and integrations.

**Use:** In use.  
**Namespace:** `kube-system`. **Argo CD project:** `default`.

Application definition: [argocd-apps/sealed-secrets.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/sealed-secrets.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://bitnami.github.io/sealed-secrets | `chart=sealed-secrets` | `2.19.1` | `sealed-secrets` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `sealed-secrets` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/sealed-secrets/values.yaml

[charts/sealed-secrets/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/sealed-secrets/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `image.registry` | `docker.io` |
| `image.repository` | `bitnami/sealed-secrets-controller` |
| `image.tag` | `0.38.4` |
| `image.pullPolicy` | `IfNotPresent` |
| `secretName` | `sealed-secrets-key` |
| `livenessProbe.enabled` | `True` |
| `readinessProbe.enabled` | `True` |
| `startupProbe.enabled` | `False` |
| `podSecurityContext.enabled` | `True` |
| `podSecurityContext.fsGroup` | `65534` |
| `podSecurityContext.seccompProfile.type` | `RuntimeDefault` |
| `containerSecurityContext.enabled` | `True` |
| `containerSecurityContext.readOnlyRootFilesystem` | `True` |
| `containerSecurityContext.runAsNonRoot` | `True` |
| `containerSecurityContext.runAsUser` | `1001` |
| `containerSecurityContext.allowPrivilegeEscalation` | `False` |
| `containerSecurityContext.capabilities.drop[0]` | `ALL` |
| `service.type` | `ClusterIP` |
| `service.port` | `8080` |
| `ingress.enabled` | `False` |
| `ingress.pathType` | `ImplementationSpecific` |
| `ingress.hostname` | `sealed-secrets.local` |
| `ingress.path` | `/v1/cert.pem` |
| `ingress.tls` | `False` |
| `ingress.selfSigned` | `False` |
| `networkPolicy.enabled` | `False` |
| `networkPolicy.egress.enabled` | `False` |
| `metrics.prometheusRule.enabled` | `False` |
| `metrics.prometheusRule.groups[0].name` | `sealed-secrets-controller.rules` |
| `metrics.prometheusRule.groups[0].rules[0].alert` | `SealedSecretsControllerNotReady` |
| `metrics.prometheusRule.groups[0].rules[0].expr` | `[multiline configuration; see source]` |
| `metrics.prometheusRule.groups[0].rules[0].for` | `10m` |
| `metrics.prometheusRule.groups[0].rules[0].labels.severity` | `critical` |
| `metrics.prometheusRule.groups[0].rules[0].annotations.summary` | `Sealed Secrets controller is not Synced` |
| `metrics.prometheusRule.groups[0].rules[0].annotations.description` | `At least one SealedSecret is in a non-synced state (0 or -1). Check controller logs and secret reconciliation status.` |
| `metrics.serviceMonitor.enabled` | `False` |
| `metrics.serviceMonitor.honorLabels` | `True` |
| `metrics.dashboards.create` | `False` |
| `metrics.service.type` | `ClusterIP` |
| `metrics.service.port` | `8081` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `ingress.enabled`
- `metrics.prometheusRule.enabled`
- `metrics.serviceMonitor.enabled`
- `networkPolicy.egress.enabled`
- `networkPolicy.enabled`
- `startupProbe.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `affinity`
- `ingress.annotations`
- `ingress.apiVersion`
- `ingress.extraHosts`
- `ingress.extraPaths`
- `ingress.extraTls`
- `ingress.ingressClassName`
- `ingress.secrets`
- `nodeSelector`
- `resources.limits`
- `resources.requests`
- `tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get sealed-secrets
argocd app diff sealed-secrets
kubectl -n kube-system get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
