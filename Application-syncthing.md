# 🔄 Syncthing file synchronization

Syncthing provides peer-to-peer file sync. The management UI is **https://syncthing.k8s.harish2k01.xyz** in namespace `syncthing`; device connections use a different network path from that web UI.

## Web access, peers, and stored data

HTTPRoute `syncthing` sends web requests to Service `syncthing:8384`. The LoadBalancer Service uses **10.10.10.252**, TCP/UDP **22000** for synchronization, and UDP **21027** for discovery. An authenticated HTTPS tunnel to the UI does not establish raw peer-port reachability. Local discovery broadcasts may not cross routed subnets.

Deployment `syncthing` uses UID/GID 1000. Longhorn claim `syncthing` (512Mi) stores `/var/syncthing`, including device identity/configuration. `syncthing-warehouse-pvc` binds static NFS PV `syncthing-warehouse-pv` at **10.10.10.104:/mnt/Personal/Warehouse**, mounted inside the container at `/data/warehouse`. Folder IDs, paths, peer IDs, addresses, ignores, and sharing relationships are application configuration. Check the mounted path against the folder registered in the UI rather than assuming the export root is the intended folder.

## UI works but devices are disconnected

```sh
kubectl -n syncthing get service syncthing -o wide
kubectl -n syncthing get endpointslice -l kubernetes.io/service-name=syncthing
kubectl -n syncthing logs deployment/syncthing --tail=120
```

Expect LoadBalancer IP 10.10.10.252 and ready endpoints on the configured ports. Check the peer address/error in the UI next. An explicit `tcp://10.10.10.252:22000` requires reachability to that LAN address; HTTPS through Cloudflare does not test it. Check firewall/routing from the actual peer and relay/direct connection choice. Replacing device certificates does not fix an unreachable port.

## Folder is out of sync or writes fail

```sh
kubectl -n syncthing get pvc syncthing syncthing-warehouse-pvc
kubectl get pv syncthing-warehouse-pv
kubectl -n syncthing describe deployment syncthing
kubectl -n syncthing get events --sort-by=.lastTimestamp
```

`FailedMount` points to NFS/export connectivity through [Storage](Storage-and-databases). Permission denied calls for export ACL/ownership that permits UID/GID 1000. If mounts work, the folder's UI error list distinguishes folder ID mismatches, ignored files, conflicts, and space errors. A Bound static claim does not report free space on TrueNAS.

Before rescanning or overwriting, decide which peer holds the authoritative copy. An empty directory from a missing export can propagate deletion, so verify the real NFS mount before resuming sync.

## UI is inaccessible

```sh
kubectl -n syncthing port-forward service/syncthing 8384:8384
kubectl -n syncthing get httproute syncthing -o yaml
```

Open `http://127.0.0.1:8384`. If it works, check accepted/resolved route conditions and the shared ingress/access path. If it fails, return to pod logs/readiness.

## Backup and recovery

Preserve both device identity/config and actual Warehouse data. Config alone restores relationships, not files; files alone may require re-pairing a new identity. Sync propagates mistakes and is not a versioned backup. Before reconnecting a restored node, review folder modes/deletion history and which copy should win. [Live storage reference](Live-storage-reference) records PVs and backup coverage.

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/syncthing.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/syncthing/values.yaml).
- [Supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/syncthing).
