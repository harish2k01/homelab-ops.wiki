# bentopdf

Self-hosted PDF tools exposed through the application routing layer.

**Use:** In use.  
**Namespace:** `bentopdf`. **Argo CD project:** `default`.

Application definition: [argocd-apps/bentopdf.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/bentopdf.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=bentopdf` | `0.1.3` | `bentopdf` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `bentopdf` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/bentopdf/values.yaml

[charts/bentopdf/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/bentopdf/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `ghcr.io/alam00000/bentopdf-simple` |
| `image.pullPolicy` | `IfNotPresent` |
| `image.tag` | `2.8.4` |
| `service.type` | `ClusterIP` |
| `service.port` | `80` |
| `service.targetPort` | `8080` |
| `ingress.enabled` | `False` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `bentopdf.k8s.harish2k01.xyz` |
| `httpRoute.rules[0].matches[0].path.type` | `PathPrefix` |
| `httpRoute.rules[0].matches[0].path.value` | `/` |
| `livenessProbe.httpGet.path` | `/` |
| `livenessProbe.httpGet.port` | `http` |
| `readinessProbe.httpGet.path` | `/` |
| `readinessProbe.httpGet.port` | `http` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `ingress.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `affinity`
- `ingress.annotations`
- `ingress.className`
- `ingress.hosts`
- `ingress.tls`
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
argocd app get bentopdf
argocd app diff bentopdf
kubectl -n bentopdf get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
