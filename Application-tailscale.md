# tailscale

Private-network connectivity endpoint with a Secret-supplied authentication key and persistent state.

**Use:** In use.  
**Namespace:** `tailscale`. **Argo CD project:** `default`.

Application definition: [argocd-apps/tailscale.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/tailscale.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=tailscale` | `0.1.1` | `tailscale` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `tailscale` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/tailscale` | `main` | `tailscale` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: none explicitly declared.

Ignored-difference rules are declared for:
- apps/StatefulSet tailscale; paths: /spec/template/spec/containers/0/env/4/value

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/tailscale/values.yaml

[charts/tailscale/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/tailscale/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `2` |
| `image.repository` | `tailscale/tailscale` |
| `image.tag` | `v1.96.5` |
| `image.pullPolicy` | `IfNotPresent` |
| `authKey.existingSecret` | `tailscale-auth-secret` |
| `persistence.enabled` | `True` |
| `persistence.size` | `128Mi` |
| `persistence.storageClassName` | `longhorn` |
| `service.enabled` | `True` |
| `service.type` | `ClusterIP` |
| `service.port` | `9002` |
| `service.targetPort` | `9002` |
| `service.portName` | `http` |

</details>

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

<details><summary>Relevant fields with no repository override</summary>

- `resources`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| Namespace | `tailscale` | Additional Kubernetes configuration supplied alongside the chart. | [manifests/tailscale/namespace.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/tailscale/namespace.yaml) |
| SealedSecret | `tailscale-auth-secret` | Encrypted credential delivery; payload omitted. | [manifests/tailscale/tailscale-auth-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/tailscale/tailscale-auth-secret.yaml) |

## Operations

```sh
argocd app get tailscale
argocd app diff tailscale
kubectl -n tailscale get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
