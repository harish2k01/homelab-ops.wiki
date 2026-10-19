# adguard-home

DNS filtering and local DNS management for the homelab.

**Use:** In use.  
**Namespace:** `adguard-home`. **Argo CD project:** `default`.

Application definition: [argocd-apps/adguard-home.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/adguard-home.yaml).

## DNS and management paths

AdGuard Home provides DNS filtering and local DNS administration. DNS listener
exposure and the management UI are separate services/ports in the chart values;
the UI's HTTP route does not provide DNS service by itself. Supporting manifests
are supplied as an additional Argo CD source. DNS rewrites, clients, filter lists,
and UI-created policy may live in the application's persistent configuration
rather than individual Git-managed Kubernetes resources.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=adguard-home` | `0.1.2` | `adguard-home` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `adguard-home` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/adguard-home` | `main` | `adguard-home` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/adguard-home/values.yaml

[charts/adguard-home/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/adguard-home/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `adguard/adguardhome` |
| `image.tag` | `v0.107.76` |
| `image.pullPolicy` | `IfNotPresent` |
| `service.type` | `LoadBalancer` |
| `service.annotations.metallb.universe.tf/loadBalancerIPs` | `[private address]` |
| `service.externalTrafficPolicy` | `Local` |
| `service.ports[0].name` | `dns-tcp` |
| `service.ports[0].port` | `53` |
| `service.ports[0].targetPort` | `dns-tcp` |
| `service.ports[0].protocol` | `TCP` |
| `service.ports[1].name` | `dns-udp` |
| `service.ports[1].port` | `53` |
| `service.ports[1].targetPort` | `dns-udp` |
| `service.ports[1].protocol` | `UDP` |
| `containerPorts[0].containerPort` | `80` |
| `containerPorts[1].containerPort` | `3000` |
| `containerPorts[2].containerPort` | `53` |
| `containerPorts[3].containerPort` | `53` |
| `persistence.accessModes[0]` | `ReadWriteOnce` |
| `persistence.size` | `512Mi` |
| `persistence.storageClassName` | `longhorn` |
| `persistence.work.mountPath` | `/opt/adguardhome/work` |
| `persistence.work.subPath` | `work` |
| `persistence.conf.mountPath` | `/opt/adguardhome/conf` |
| `persistence.conf.subPath` | `conf` |
| `livenessProbe.tcpSocket.port` | `http` |
| `readinessProbe.tcpSocket.port` | `http` |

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
| Service | `adguard-home-web` | Additional Kubernetes configuration supplied alongside the chart. | [manifests/adguard-home/web.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/adguard-home/web.yaml) |
| HTTPRoute | `adguard-home` | Gateway: traefik/traefik-gateway; Backends: adguard-home-web:80; Hosts: adguard.k8s.harish2k01.xyz | [manifests/adguard-home/web.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/adguard-home/web.yaml) |

## Operations

```sh
argocd app get adguard-home
argocd app diff adguard-home
kubectl -n adguard-home get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
