# 💾 Longhorn persistent storage

Longhorn provides block volumes for application configuration, databases, and monitoring state. Its managers and CSI components run in **longhorn-system**; the UI is **https://longhorn.k8s.harish2k01.xyz**, routed to **longhorn-frontend:80**.

The default storage class uses **two replicas** and **Retain**. This protects against some disk/node failures but is not an independent backup. The current backup target URL is empty. A historical Tailscale Backup object records completion in May 2026, but that does not establish a reachable destination or usable restore today. Check backup coverage and restore viability separately from volume health.

## When a pod cannot attach or mount its disk

```sh
kubectl get storageclass longhorn -o yaml
kubectl -n longhorn-system get pods -o wide
kubectl -n longhorn-system get volumes.longhorn.io
kubectl -n longhorn-system get nodes.longhorn.io
kubectl get volumeattachment
```

Start with the affected pod's events, then its PVC and PV. Map the PV's CSI volumeHandle to the Longhorn Volume. Check attached node, robustness, replica scheduling, and disk capacity. A multi-attach error after a node interruption requires confirming the previous writer is stopped before considering detachment.

## When a volume is degraded or backups are missing

```sh
kubectl -n longhorn-system get replicas.longhorn.io
kubectl -n longhorn-system get backuptargets.longhorn.io
kubectl -n longhorn-system get recurringjobs.longhorn.io
kubectl -n longhorn-system get backups.longhorn.io
kubectl -n longhorn-system logs daemonset/longhorn-manager --tail=100
```

Degraded often means fewer healthy replicas than requested; inspect the responsible node/disk rather than repeatedly restarting the application. A configured backup target and recurring job do not prove a backup completed. Confirm usable backup records and restore testing separately.

Before salvage, forced detach, replica removal, or claim replacement, identify the authoritative volume and establish whether another writer is alive. Those actions can cause corruption and need a deliberate recovery plan. Fix eligible storage capacity/connectivity first; allow normal rebuild where possible.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/longhorn/values.yaml), [manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/longhorn), [Live storage reference](Live-storage-reference).
