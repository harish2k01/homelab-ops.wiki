# 🗂️ Shared media infrastructure

The `infra` Argo Application applies the repository's Kustomize root under **infra/**. Its critical shared resource is the media NAS volume: PV **media-vault-pv** → PVC **media/media-vault-pvc** → NFS **10.10.10.104:/mnt/MasterPool/Vault**.

The volume is **1 TiB**, **ReadWriteMany**, explicitly bound by `volumeName`, with an empty `storageClassName` and **Retain** reclaim policy. It supplies common storage to the media stack. Media application config/database claims are separate; a healthy config disk does not prove the shared library is mounted.

## When several media apps fail together

```sh
kubectl -n argocd describe application infra
kubectl get pv media-vault-pv
kubectl -n media get pvc media-vault-pvc
kubectl -n media get pods -o wide
kubectl -n media get events --sort-by=.lastTimestamp
```

Expect the PV and claim to be Bound to each other. If every consumer has mount failures, inspect NFS server/export access and [NFS CSI](Application-csi-driver-nfs). If only one app fails, inspect that pod's mountPath/subPath and process UID/GID instead of changing the common PV.

## When Argo reports a Kustomize or ownership problem

```sh
kubectl kustomize infra
argocd app get infra
argocd app diff infra
```

Run the render command from the repository root. Check `infra/kustomization.yaml` and its referenced media resources. The Application's destination namespace is not evidence that all its objects live in `argocd`; the PVC explicitly lives in `media`, and the PV is cluster-scoped.

Before any PV/PVC rebinding, identify every consumer and establish a NAS snapshot/backup. Retain protects against automatic data reclamation after claim deletion, but does not preserve the claim binding or protect the export from application deletion. Fix the source manifests and reconcile through the normal GitOps process.

Sources: [infra root](https://github.com/harish2k01/homelab-ops/tree/main/infra), [media guide](Media-services), [storage reference](Live-storage-reference).
