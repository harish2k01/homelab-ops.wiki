# headlamp

Kubernetes administration UI. Its route and authentication configuration are independent of Argo CD.

**Use:** In use.  
**Namespace:** `headlamp`. **Argo CD project:** `default`.

Application definition: [argocd-apps/headlamp.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/headlamp.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://kubernetes-sigs.github.io/headlamp | `chart=headlamp` | `0.44.0` | `headlamp` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `headlamp` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/headlamp` | `main` | `headlamp` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/headlamp/values.yaml

[charts/headlamp/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/headlamp/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.registry` | `ghcr.io` |
| `image.repository` | `headlamp-k8s/headlamp` |
| `image.pullPolicy` | `IfNotPresent` |
| `config.oidc.externalSecret.enabled` | `False` |
| `config.staticPlugins.enabled` | `True` |
| `config.clusterInventory.enabled` | `False` |
| `securityContext.runAsNonRoot` | `True` |
| `securityContext.privileged` | `False` |
| `securityContext.runAsUser` | `100` |
| `securityContext.runAsGroup` | `101` |
| `service.type` | `ClusterIP` |
| `service.port` | `80` |
| `persistentVolumeClaim.enabled` | `False` |
| `ingress.enabled` | `False` |
| `httpRoute.enabled` | `False` |
| `resources.limits.cpu` | `100m` |
| `resources.limits.memory` | `128Mi` |
| `resources.requests.cpu` | `100m` |
| `resources.requests.memory` | `128Mi` |
| `pluginsManager.enabled` | `False` |
| `podDisruptionBudget.enabled` | `False` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `config.clusterInventory.enabled`
- `config.oidc.externalSecret.enabled`
- `httpRoute.enabled`
- `ingress.enabled`
- `persistentVolumeClaim.enabled`
- `pluginsManager.enabled`
- `podDisruptionBudget.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `affinity`
- `ingress.annotations`
- `ingress.hosts`
- `ingress.ingressClassName`
- `ingress.labels`
- `ingress.tls`
- `nodeSelector`
- `tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| HTTPRoute | `headlamp` | Gateway: traefik/traefik-gateway; Backends: headlamp:80; Hosts: headlamp.k8s.harish2k01.xyz | [manifests/headlamp/headlamp-traefik-route.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/headlamp/headlamp-traefik-route.yaml) |

## Operations

```sh
argocd app get headlamp
argocd app diff headlamp
kubectl -n headlamp get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
