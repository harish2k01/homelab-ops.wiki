# cloudflared

Runs Cloudflare Tunnel connectivity using a separately supplied tunnel credential.

**Use:** In use.  
**Namespace:** `cloudflare`. **Argo CD project:** `default`.

Application definition: [argocd-apps/cloudflared.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/cloudflared.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=cloudflared` | `0.1.1` | `cloudflared` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `cloudflared` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/cloudflared/values.yaml

[charts/cloudflared/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/cloudflared/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `2` |
| `image.repository` | `cloudflare/cloudflared` |
| `image.tag` | `2026.3.0` |
| `image.pullPolicy` | `IfNotPresent` |
| `token.secretName` | `cloudflare-tunnel-token` |
| `token.sealedSecret.enabled` | `[credential value omitted]` |
| `cloudflared.metrics.enabled` | `True` |
| `cloudflared.metrics.address` | `0.0.0.0:2000` |
| `cloudflared.metrics.port` | `2000` |
| `livenessProbe.httpGet.path` | `/ready` |
| `livenessProbe.httpGet.port` | `metrics` |

</details>

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get cloudflared
argocd app diff cloudflared
kubectl -n cloudflare get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
