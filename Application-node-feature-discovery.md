# node-feature-discovery

Classifies node hardware, including hypervisor detection used to select physical-disk monitoring nodes.

**Use:** In use.  
**Namespace:** `monitoring`. **Argo CD project:** `default`.

Application definition: [argocd-apps/node-feature-discovery.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/node-feature-discovery.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://kubernetes-sigs.github.io/node-feature-discovery/charts | `chart=node-feature-discovery` | `0.19.0` | `node-feature-discovery` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `node-feature-discovery` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`, `ServerSideApply=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/node-feature-discovery/values.yaml

[charts/node-feature-discovery/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/node-feature-discovery/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `master.resources.requests.cpu` | `20m` |
| `master.resources.requests.memory` | `64Mi` |
| `master.resources.limits.memory` | `256Mi` |
| `worker.resources.requests.cpu` | `5m` |
| `worker.resources.requests.memory` | `64Mi` |
| `worker.resources.limits.memory` | `128Mi` |
| `gc.resources.requests.cpu` | `5m` |
| `gc.resources.requests.memory` | `64Mi` |
| `gc.resources.limits.memory` | `128Mi` |

</details>

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get node-feature-discovery
argocd app diff node-feature-discovery
kubectl -n monitoring get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
