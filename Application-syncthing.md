# syncthing

Peer-to-peer synchronization service with persistent state and dedicated service exposure.

**Use:** In use.  
**Namespace:** `syncthing`. **Argo CD project:** `default`.

Application definition: [argocd-apps/syncthing.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/syncthing.yaml).

## Web UI and peer connectivity

The Service is LoadBalancer-backed and carries a MetalLB shared-address
annotation. The concrete address is omitted here; the service mode and ports
remain documented: 8384/TCP for the UI, 22000/TCP and 22000/UDP for synchronization,
and 21027/UDP for discovery. An HTTPRoute is also enabled for the UI.

Configuration persists at `/var/syncthing` on a 512 Mi Longhorn claim. HTTP access
through Traefik and synchronization/discovery ports are separate traffic paths.
Peer device IDs, trusted peer relationships, and per-folder synchronization
configuration are application state and are not reproduced by the Kubernetes
Service declaration.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=syncthing` | `0.1.0` | `syncthing` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `syncthing` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/syncthing` | `main` | `syncthing` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/syncthing/values.yaml

[charts/syncthing/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/syncthing/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `replicaCount` | `1` |
| `image.repository` | `syncthing/syncthing` |
| `image.tag` | `2.1.0` |
| `image.pullPolicy` | `IfNotPresent` |
| `env.PUID` | `1000` |
| `env.PGID` | `1000` |
| `env.TZ` | `Asia/Kolkata` |
| `env.STGUIADDRESS` | `0.0.0.0:8384` |
| `service.type` | `LoadBalancer` |
| `service.annotations.metallb.io/allow-shared-ip` | `homelab-gateway` |
| `service.annotations.metallb.io/loadBalancerIPs` | `[private address]` |
| `service.externalTrafficPolicy` | `Cluster` |
| `service.ports[0].name` | `http` |
| `service.ports[0].port` | `8384` |
| `service.ports[0].targetPort` | `http` |
| `service.ports[0].protocol` | `TCP` |
| `service.ports[1].name` | `sync-tcp` |
| `service.ports[1].port` | `22000` |
| `service.ports[1].targetPort` | `sync-tcp` |
| `service.ports[1].protocol` | `TCP` |
| `service.ports[2].name` | `sync-udp` |
| `service.ports[2].port` | `22000` |
| `service.ports[2].targetPort` | `sync-udp` |
| `service.ports[2].protocol` | `UDP` |
| `service.ports[3].name` | `discovery` |
| `service.ports[3].port` | `21027` |
| `service.ports[3].targetPort` | `discovery` |
| `service.ports[3].protocol` | `UDP` |
| `containerPorts[0].containerPort` | `8384` |
| `containerPorts[1].containerPort` | `22000` |
| `containerPorts[2].containerPort` | `22000` |
| `containerPorts[3].containerPort` | `21027` |
| `persistence.config.enabled` | `True` |
| `persistence.config.mountPath` | `/var/syncthing` |
| `persistence.config.accessModes[0]` | `ReadWriteOnce` |
| `persistence.config.size` | `512Mi` |
| `persistence.config.storageClassName` | `longhorn` |
| `syncFolders.enabled` | `True` |
| `syncFolders.existingClaim` | `syncthing-warehouse-pvc` |
| `syncFolders.mounts[0].mountPath` | `/data/warehouse` |
| `ingress.enabled` | `False` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `syncthing.k8s.harish2k01.xyz` |
| `httpRoute.rules[0].matches[0].path.type` | `PathPrefix` |
| `httpRoute.rules[0].matches[0].path.value` | `/` |
| `livenessProbe.httpGet.path` | `/rest/noauth/health` |
| `livenessProbe.httpGet.port` | `http` |
| `readinessProbe.httpGet.path` | `/rest/noauth/health` |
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
- `persistence.config.existingClaim`
- `resources`
- `tolerations`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| PersistentVolume | `syncthing-warehouse-pv` | storageClassName: ; accessModes: ['ReadWriteMany']; persistentVolumeReclaimPolicy: Retain; Capacity: {'storage': '1Ti'}; CSI driver: nfs.csi.k8s.io | [manifests/syncthing/warehouse-pv.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/syncthing/warehouse-pv.yaml) |
| PersistentVolumeClaim | `syncthing-warehouse-pvc` | storageClassName: ; accessModes: ['ReadWriteMany']; Capacity: {'storage': '1Ti'} | [manifests/syncthing/warehouse-pvc.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/syncthing/warehouse-pvc.yaml) |

## Operations

```sh
argocd app get syncthing
argocd app diff syncthing
kubectl -n syncthing get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
