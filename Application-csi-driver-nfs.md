# csi-driver-nfs

Provides Kubernetes access to NFS-backed persistent volumes; it is distinct from Longhorn block storage.

**Use:** In use.  
**Namespace:** `kube-system`. **Argo CD project:** `default`.

Application definition: [argocd-apps/csi-driver-nfs.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/csi-driver-nfs.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts | `chart=csi-driver-nfs` | `4.13.4` | `csi-driver-nfs` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `csi-driver-nfs` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/csi-driver-nfs/values.yaml

[charts/csi-driver-nfs/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/csi-driver-nfs/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `image.baseRepo` | `registry.k8s.io` |
| `image.nfs.repository` | `registry.k8s.io/sig-storage/nfsplugin` |
| `image.nfs.tag` | `v4.13.4` |
| `image.nfs.pullPolicy` | `IfNotPresent` |
| `image.csiProvisioner.repository` | `/sig-storage/csi-provisioner` |
| `image.csiProvisioner.tag` | `v6.3.0` |
| `image.csiProvisioner.pullPolicy` | `IfNotPresent` |
| `image.csiResizer.repository` | `/sig-storage/csi-resizer` |
| `image.csiResizer.tag` | `v2.2.0` |
| `image.csiResizer.pullPolicy` | `IfNotPresent` |
| `image.csiSnapshotter.repository` | `/sig-storage/csi-snapshotter` |
| `image.csiSnapshotter.tag` | `v8.6.0` |
| `image.csiSnapshotter.pullPolicy` | `IfNotPresent` |
| `image.livenessProbe.repository` | `/sig-storage/livenessprobe` |
| `image.livenessProbe.tag` | `v2.19.0` |
| `image.livenessProbe.pullPolicy` | `IfNotPresent` |
| `image.nodeDriverRegistrar.repository` | `/sig-storage/csi-node-driver-registrar` |
| `image.nodeDriverRegistrar.tag` | `v2.17.0` |
| `image.nodeDriverRegistrar.pullPolicy` | `IfNotPresent` |
| `image.externalSnapshotter.repository` | `/sig-storage/snapshot-controller` |
| `image.externalSnapshotter.tag` | `v8.6.0` |
| `image.externalSnapshotter.pullPolicy` | `IfNotPresent` |
| `controller.replicas` | `1` |
| `controller.priorityClassName` | `system-cluster-critical` |
| `controller.resources.csiProvisioner.limits.memory` | `400Mi` |
| `controller.resources.csiProvisioner.requests.cpu` | `10m` |
| `controller.resources.csiProvisioner.requests.memory` | `20Mi` |
| `controller.resources.csiResizer.limits.memory` | `400Mi` |
| `controller.resources.csiResizer.requests.cpu` | `10m` |
| `controller.resources.csiResizer.requests.memory` | `20Mi` |
| `controller.resources.csiSnapshotter.limits.memory` | `200Mi` |
| `controller.resources.csiSnapshotter.requests.cpu` | `10m` |
| `controller.resources.csiSnapshotter.requests.memory` | `20Mi` |
| `controller.resources.livenessProbe.limits.memory` | `100Mi` |
| `controller.resources.livenessProbe.requests.cpu` | `10m` |
| `controller.resources.livenessProbe.requests.memory` | `20Mi` |
| `controller.resources.nfs.limits.memory` | `200Mi` |
| `controller.resources.nfs.requests.cpu` | `10m` |
| `controller.resources.nfs.requests.memory` | `20Mi` |
| `nodeDriverRegistrar.livenessProbe.enabled` | `True` |
| `node.priorityClassName` | `system-cluster-critical` |
| `node.resources.livenessProbe.limits.memory` | `100Mi` |
| `node.resources.livenessProbe.requests.cpu` | `10m` |
| `node.resources.livenessProbe.requests.memory` | `20Mi` |
| `node.resources.nodeDriverRegistrar.limits.memory` | `100Mi` |
| `node.resources.nodeDriverRegistrar.requests.cpu` | `10m` |
| `node.resources.nodeDriverRegistrar.requests.memory` | `20Mi` |
| `node.resources.nfs.limits.memory` | `300Mi` |
| `node.resources.nfs.requests.cpu` | `10m` |
| `node.resources.nfs.requests.memory` | `20Mi` |
| `externalSnapshotter.enabled` | `False` |
| `externalSnapshotter.priorityClassName` | `system-cluster-critical` |
| `externalSnapshotter.controller.replicas` | `1` |
| `externalSnapshotter.resources.limits.memory` | `300Mi` |
| `externalSnapshotter.resources.requests.cpu` | `10m` |
| `externalSnapshotter.resources.requests.memory` | `20Mi` |
| `externalSnapshotter.customResourceDefinitions.enabled` | `True` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `externalSnapshotter.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `controller.affinity`
- `controller.nodeSelector`
- `node.affinity`
- `node.nodeSelector`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| — | — | Supporting configuration is supplied through chart values; no separate resource source is declared | — |

## Operations

```sh
argocd app get csi-driver-nfs
argocd app diff csi-driver-nfs
kubectl -n kube-system get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
