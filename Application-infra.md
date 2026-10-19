# infra

Shared Kustomize application. Its root currently includes the media overlay and shared media storage resources.

**Use:** In use.  
**Namespace:** `argocd`. **Argo CD project:** `default`.

Application definition: [argocd-apps/infra.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/infra.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://github.com/harish2k01/homelab-ops | `path=infra` | `main` | `infra` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

Ignored-difference rules are declared for:
- cert-manager.io/CertificateRequest all matching resources; paths: resource-level rule
- acme.cert-manager.io/Order all matching resources; paths: resource-level rule
- acme.cert-manager.io/Challenge all matching resources; paths: resource-level rule

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

This Application deploys repository manifests directly; it has no separate Helm values file.

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| PersistentVolume | `media-vault-pv` | storageClassName: ; accessModes: ['ReadWriteMany']; persistentVolumeReclaimPolicy: Retain; Capacity: {'storage': '1Ti'}; CSI driver: nfs.csi.k8s.io | [infra/media/media-vault-pv.yaml](https://github.com/harish2k01/homelab-ops/blob/main/infra/media/media-vault-pv.yaml) |
| PersistentVolumeClaim | `media-vault-pvc` | storageClassName: ; accessModes: ['ReadWriteMany']; Capacity: {'storage': '1Ti'} | [infra/media/media-vault-pvc.yaml](https://github.com/harish2k01/homelab-ops/blob/main/infra/media/media-vault-pvc.yaml) |

## Operations

```sh
argocd app get infra
argocd app diff infra
kubectl -n argocd get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
