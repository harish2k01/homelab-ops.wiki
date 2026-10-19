# longhorn

Distributed persistent block storage, storage classes, CSI services, and a routed management UI.

**Use:** In use.  
**Namespace:** `longhorn-system`. **Argo CD project:** `default`.

Application definition: [argocd-apps/longhorn.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/longhorn.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://charts.longhorn.io | `chart=longhorn` | `1.11.1` | `longhorn` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `longhorn` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/longhorn` | `main` | `longhorn` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/longhorn/values.yaml

[charts/longhorn/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/longhorn/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `global.cattle.windowsCluster.enabled` | `False` |
| `global.cattle.windowsCluster.nodeSelector.kubernetes.io/os` | `linux` |
| `networkPolicies.enabled` | `False` |
| `networkPolicies.type` | `k3s` |
| `image.longhorn.engine.repository` | `longhornio/longhorn-engine` |
| `image.longhorn.engine.tag` | `v1.11.1` |
| `image.longhorn.manager.repository` | `longhornio/longhorn-manager` |
| `image.longhorn.manager.tag` | `v1.11.1` |
| `image.longhorn.ui.repository` | `longhornio/longhorn-ui` |
| `image.longhorn.ui.tag` | `v1.11.1` |
| `image.longhorn.instanceManager.repository` | `longhornio/longhorn-instance-manager` |
| `image.longhorn.instanceManager.tag` | `v1.11.1` |
| `image.longhorn.shareManager.repository` | `longhornio/longhorn-share-manager` |
| `image.longhorn.shareManager.tag` | `v1.11.1` |
| `image.longhorn.backingImageManager.repository` | `longhornio/backing-image-manager` |
| `image.longhorn.backingImageManager.tag` | `v1.11.1` |
| `image.longhorn.supportBundleKit.repository` | `longhornio/support-bundle-kit` |
| `image.longhorn.supportBundleKit.tag` | `v0.0.81` |
| `image.csi.attacher.repository` | `longhornio/csi-attacher` |
| `image.csi.attacher.tag` | `v4.11.0` |
| `image.csi.provisioner.repository` | `longhornio/csi-provisioner` |
| `image.csi.provisioner.tag` | `v5.3.0-20260225` |
| `image.csi.nodeDriverRegistrar.repository` | `longhornio/csi-node-driver-registrar` |
| `image.csi.nodeDriverRegistrar.tag` | `v2.16.0` |
| `image.csi.resizer.repository` | `longhornio/csi-resizer` |
| `image.csi.resizer.tag` | `v2.1.0` |
| `image.csi.snapshotter.repository` | `longhornio/csi-snapshotter` |
| `image.csi.snapshotter.tag` | `v8.5.0` |
| `image.csi.livenessProbe.repository` | `longhornio/livenessprobe` |
| `image.csi.livenessProbe.tag` | `v2.18.0` |
| `image.pullPolicy` | `IfNotPresent` |
| `service.ui.type` | `ClusterIP` |
| `service.manager.type` | `ClusterIP` |
| `persistence.defaultClass` | `True` |
| `persistence.defaultFsType` | `ext4` |
| `persistence.defaultClassReplicaCount` | `2` |
| `persistence.defaultDataLocality` | `best-effort` |
| `persistence.reclaimPolicy` | `Retain` |
| `persistence.volumeBindingMode` | `Immediate` |
| `persistence.migratable` | `False` |
| `persistence.disableRevisionCounter` | `true` |
| `persistence.recurringJobSelector.enable` | `True` |
| `persistence.recurringJobSelector.jobList[0]` | `{"name":"default", "isGroup":true}` |
| `persistence.backingImage.enable` | `False` |
| `persistence.defaultDiskSelector.enable` | `False` |
| `persistence.defaultNodeSelector.enable` | `False` |
| `persistence.unmapMarkSnapChainRemoved` | `ignored` |
| `persistence.dataEngine` | `v1` |
| `persistence.backupTargetName` | `default` |
| `longhornUI.replicas` | `1` |
| `ingress.enabled` | `False` |
| `ingress.host` | `sslip.io` |
| `ingress.tls` | `False` |
| `ingress.secureBackends` | `False` |
| `ingress.tlsSecret` | `longhorn.local-tls` |
| `ingress.path` | `/` |
| `ingress.pathType` | `ImplementationSpecific` |
| `httproute.enabled` | `False` |
| `httproute.path` | `/` |
| `httproute.pathType` | `PathPrefix` |
| `metrics.serviceMonitor.enabled` | `True` |
| `metrics.serviceMonitor.additionalLabels.release` | `kube-prometheus-stack` |
| `metrics.serviceMonitor.interval` | `30s` |
| `metrics.serviceMonitor.scrapeTimeout` | `10s` |
| `openshift.enabled` | `False` |
| `openshift.ui.port` | `443` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `global.cattle.windowsCluster.enabled`
- `httproute.enabled`
- `ingress.enabled`
- `networkPolicies.enabled`
- `openshift.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `defaultSettings.allowEmptyNodeSelectorVolume`
- `defaultSettings.replicaDiskSoftAntiAffinity`
- `defaultSettings.systemManagedComponentsNodeSelector`
- `global.nodeSelector`
- `global.tolerations`
- `ingress.annotations`
- `ingress.extraHosts`
- `ingress.ingressClassName`
- `ingress.secrets`
- `longhornDriver.nodeSelector`
- `longhornDriver.tolerations`
- `longhornManager.nodeSelector`
- `longhornManager.resources`
- `longhornManager.tolerations`
- `longhornUI.nodeSelector`
- `longhornUI.tolerations`
- `persistence.defaultNodeSelector.selector`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| HTTPRoute | `longhorn` | Gateway: traefik/traefik-gateway; Backends: longhorn-frontend:80; Hosts: longhorn.k8s.harish2k01.xyz | [manifests/longhorn/longhorn-httproute.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/longhorn/longhorn-httproute.yaml) |

## Operations

```sh
argocd app get longhorn
argocd app diff longhorn
kubectl -n longhorn-system get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
