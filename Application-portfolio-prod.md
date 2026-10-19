# portfolio-prod

Legacy portfolio production workload packaged as a local Helm chart.

**Use:** In use.  
**Namespace:** `portfolio`. **Argo CD project:** `default`.

Application definition: [argocd-apps/portfolio-prod.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/portfolio-prod.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://github.com/harish2k01/homelab-ops | `path=charts/portfolio-prod` | `main` | `portfolio-prod` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/portfolio-prod/values.yaml

[charts/portfolio-prod/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/portfolio-prod/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `ghcr.io/harish2k01/portfolio` |
| `image.pullPolicy` | `IfNotPresent` |
| `image.tag` | `0.14.1` |
| `service.type` | `ClusterIP` |
| `service.port` | `80` |
| `ingress.enabled` | `False` |
| `ingress.className` | `nginx` |
| `ingress.annotations.cert-manager.io/cluster-issuer` | `letsencrypt-cloudflare` |
| `ingress.hosts[0].host` | `portfolio.kube.harish2k01.xyz` |
| `ingress.hosts[0].paths[0].path` | `/` |
| `ingress.hosts[0].paths[0].pathType` | `Prefix` |
| `ingress.tls[0].hosts[0]` | `portfolio.kube.harish2k01.xyz` |
| `ingress.tls[0].secretName` | `portfolio-prod-tls` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `v1.harish2k01.xyz` |
| `httpRoute.hostnames[1]` | `portfolio-v1.k8s.harish2k01.xyz` |
| `httpRoute.rules[0].matches[0].path.type` | `PathPrefix` |
| `httpRoute.rules[0].matches[0].path.value` | `/` |
| `livenessProbe.httpGet.path` | `/` |
| `livenessProbe.httpGet.port` | `http` |
| `readinessProbe.httpGet.path` | `/` |
| `readinessProbe.httpGet.port` | `http` |
| `autoscaling.enabled` | `False` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `autoscaling.enabled`
- `ingress.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `affinity`
- `nodeSelector`
- `resources`
- `tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get portfolio-prod
argocd app diff portfolio-prod
kubectl -n portfolio get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
