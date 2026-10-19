# gh-runner-scale-set-controller

The ARC controller reconciles repository-scoped runner scale sets and their lifecycle; its GitHub App credential is supplied separately.

**Use:** In use.  
**Namespace:** `arc-systems`. **Argo CD project:** `default`.

Application definition: [argocd-apps/gh-runner-scale-set-controller.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/gh-runner-scale-set-controller.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller | `path=.` | `0.14.0` | `arc` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `gh-runner-scale-set-controller` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/actions-runner-controller` | `main` | `gh-runner-scale-set-controller` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`, `ServerSideApply=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/actions-runner-controller/gha-runner-scale-set-controller/values.yaml

[charts/actions-runner-controller/gha-runner-scale-set-controller/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/actions-runner-controller/gha-runner-scale-set-controller/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `ghcr.io/actions/gha-runner-scale-set-controller` |
| `image.pullPolicy` | `IfNotPresent` |

</details>

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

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
| SealedSecret | `arc-github-app` | Encrypted credential delivery; payload omitted. | [manifests/actions-runner-controller/arc-github-app-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/actions-runner-controller/arc-github-app-secret.yaml) |

## Operations

```sh
argocd app get gh-runner-scale-set-controller
argocd app diff gh-runner-scale-set-controller
kubectl -n arc-systems get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
