# 🗄️ NFS CSI driver

The driver `nfs.csi.k8s.io` mounts NFS shares into pods. In `kube-system`, Deployment **csi-nfs-controller** handles controller operations and DaemonSet **csi-nfs-node** provides the node-side mount integration.

The shared media volume is a static PV **media-vault-pv**, explicitly bound to **media/media-vault-pvc**. It mounts **10.10.10.104:/mnt/MasterPool/Vault**, is ReadWriteMany, and deliberately has an empty storage class. It is not a Longhorn disk. Other NFS claims and exports are listed in [Live storage reference](Live-storage-reference).

## When media pods are stuck in ContainerCreating

```sh
kubectl -n media get pvc media-vault-pvc
kubectl get pv media-vault-pv
kubectl -n media get events --sort-by=.lastTimestamp
kubectl -n kube-system get deployment csi-nfs-controller
kubectl -n kube-system get daemonset csi-nfs-node
kubectl -n kube-system get pods -l app=csi-nfs-node -o wide
```

A bound PVC plus MountVolume errors means binding succeeded but the mount path failed. Identify the affected pod's node and inspect its NFS driver pod logs. Compare other consumers: failure on every node suggests the NFS server/export/network; failure on one node suggests that node's mount/plugin path. If a label selector returns nothing, list `kube-system` pods and select the `csi-nfs-node-` pod by node.

## When mounts work but applications cannot write

Inspect the workload's UID/GID, server export permissions, and actual directory ownership. The driver sets `mountPermissions: 0`; it does not promise to correct application-specific ownership.

Restoring the server/export or permission mapping is safer than replacing the PV. Before any manual unmount or volume rebind, identify all RWX consumers and stop their writes through an approved recovery plan. The PV's Retain policy preserves a binding target; it does not back up the NAS.

Sources: [driver values](https://github.com/harish2k01/homelab-ops/blob/main/charts/csi-driver-nfs/values.yaml), [media PV](https://github.com/harish2k01/homelab-ops/blob/main/charts/media/media-vault-pv.yaml).
