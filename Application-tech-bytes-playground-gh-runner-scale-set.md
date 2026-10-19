# tech-bytes-playground-gh-runner-scale-set

Repository-scoped ephemeral GitHub Actions capacity managed by ARC. Its values define the repository URL, runner label, resource budget, and Docker-in-Docker template.

**Use:** In use.  
**Namespace:** `arc-systems`. **Argo CD project:** `default`.

Application definition: [argocd-apps/gh-runner-scale-set-tech-bytes-playground.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/gh-runner-scale-set-tech-bytes-playground.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set | `path=.` | `0.14.0` | `tech-bytes-playground-runner-set` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `tech-bytes-playground-gh-runner-scale-set` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`, `ServerSideApply=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/actions-runner-controller/gha-runner-scale-set/tech-bytes-playground-values.yaml

[charts/actions-runner-controller/gha-runner-scale-set/tech-bytes-playground-values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/actions-runner-controller/gha-runner-scale-set/tech-bytes-playground-values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `githubConfigUrl` | `https://github.com/harish2k01/tech-bytes-playground` |
| `githubConfigSecret` | `arc-github-app` |
| `runnerScaleSetName` | `tech-bytes-playground-runner` |
| `minRunners` | `0` |
| `maxRunners` | `3` |
| `containerMode.type` | `dind` |
| `template.spec.containers[0].resources.requests.cpu` | `500m` |
| `template.spec.containers[0].resources.requests.memory` | `1Gi` |
| `template.spec.containers[0].resources.limits.cpu` | `1500m` |
| `template.spec.containers[0].resources.limits.memory` | `2.5Gi` |
| `controllerServiceAccount.namespace` | `arc-systems` |

</details>

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get tech-bytes-playground-gh-runner-scale-set
argocd app diff tech-bytes-playground-gh-runner-scale-set
kubectl -n arc-systems get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
