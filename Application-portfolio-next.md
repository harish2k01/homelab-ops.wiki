# portfolio-next

Current portfolio workload using a published chart and repository-managed image identity and routing values.

**Use:** In use.  
**Namespace:** `portfolio`. **Argo CD project:** `default`.

Application definition: [argocd-apps/portfolio-next.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/portfolio-next.yaml).

## Release-to-cluster path

This Application consumes the published `portfolio-next` Helm chart, with its
image identity and HTTPRoute values supplied by this repository. The reusable
image updater writes the released tag and optional SHA-256 digest into those
values. Digest changes can therefore trigger a rollout even when a tag is reused.

The workload's ARC runner is a separate Application; application deployment and
CI capacity have independent health and configuration. A successful build or
registry publication does not establish that Argo CD has reconciled the image.
The deployment's image, ready replicas, Service, and route provide the remaining
verification points. The exact resource budget and public host configuration are
listed in the configuration section.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=portfolio-next` | `0.1.0` | `portfolio-next` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `portfolio-next` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/portfolio-next/values.yaml

[charts/portfolio-next/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/portfolio-next/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `2` |
| `image.repository` | `ghcr.io/harish2k01/portfolio-next` |
| `image.tag` | `v0.4.0` |
| `image.digest` | `sha256:af4aa7f6194c9e3d54550f3423d719c0922a9b30bc52be5e7062e19014cbe54f` |
| `image.pullPolicy` | `IfNotPresent` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `harish2k01.xyz` |
| `httpRoute.hostnames[1]` | `portfolio.k8s.harish2k01.xyz` |
| `resources.requests.cpu` | `10m` |
| `resources.requests.memory` | `32Mi` |
| `resources.limits.cpu` | `250m` |
| `resources.limits.memory` | `128Mi` |

</details>

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get portfolio-next
argocd app diff portfolio-next
kubectl -n portfolio get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
