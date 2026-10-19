# homepage

Service-discovery and homelab landing dashboard configured through its chart values.

**Use:** In use.  
**Namespace:** `homepage`. **Argo CD project:** `default`.

Application definition: [argocd-apps/homepage.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/homepage.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=homepage` | `0.1.0` | `homepage` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `homepage` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/homepage/values.yaml

[charts/homepage/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/homepage/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `ghcr.io/gethomepage/homepage` |
| `image.tag` | `v1.13.1` |
| `image.pullPolicy` | `IfNotPresent` |
| `podSecurityContext.fsGroup` | `1000` |
| `env.TZ` | `Asia/Kolkata` |
| `env.PUID` | `1000` |
| `env.PGID` | `1000` |
| `homepage.config.enabled` | `False` |
| `persistence.config.enabled` | `True` |
| `persistence.config.size` | `128Mi` |
| `persistence.config.storageClassName` | `longhorn` |
| `persistence.config.mountPath` | `/app/config` |
| `extraVolumeMounts[0].mountPath` | `/app/public/images` |
| `service.type` | `ClusterIP` |
| `service.port` | `3000` |
| `ingress.enabled` | `False` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `skynet.k8s.harish2k01.xyz` |
| `httpRoute.rules[0].matches[0].path.type` | `PathPrefix` |
| `httpRoute.rules[0].matches[0].path.value` | `/` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `homepage.config.enabled`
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
argocd app get homepage
argocd app diff homepage
kubectl -n homepage get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
