# Storage and databases

## Two storage models

Longhorn supplies the default dynamic block-storage class. The checked-in default class uses ext4, two replicas, best-effort data locality, immediate binding, and a `Retain` reclaim policy. Application PVCs usually request `longhorn` explicitly. Replication provides storage redundancy; it does not replace a database-aware backup or protect against every deletion or application-level corruption.

A `weekly-filesystem-trim` Longhorn RecurringJob runs `filesystem-trim` at `45 4 * * 0` for the default recurring-job group, with concurrency two. The expression is interpreted by the controller's scheduling environment; this page does not assume an additional timezone override.

The NFS CSI driver also defines an `nfs-csi` StorageClass with `Retain`, immediate binding, and NFS 4.1. Separate, static NFS PV/PVC pairs deliberately use `storageClassName: ""` and explicit `volumeName` binding. These static claims do not ask either dynamic provisioner to create a volume.

| Dataset role | Claim / namespace | Binding and access |
| --- | --- | --- |
| Shared media | `media-vault-pvc` / `media` | Explicit PV, 1 TiB request, ReadWriteMany |
| Syncthing warehouse | `syncthing-warehouse-pvc` / `syncthing` | Explicit PV, 1 TiB request, ReadWriteMany |
| Immich managed library | `immich-library-pvc` / `immich` | Static NFS-backed library |
| Immich external library | `immich-external-library-pvc` / `immich` | Static NFS-backed external library, mounted read-only by the server |

Private server addresses, export paths, and volume identifiers are intentionally omitted. Claim names, access modes, and application mount behavior remain documented because they explain the integration. PV capacity is the Kubernetes declaration; it does not independently reserve or enforce an NFS server-side quota.

## Dedicated PostgreSQL clusters

CloudNativePG manages two explicitly declared `postgresql.cnpg.io/v1` Cluster resources:

| Cluster | Namespace | Instances | Data PVC | Application connection |
| --- | --- | --- | --- | --- |
| `immich-database` | `immich` | 1 | 5 GiB, `longhorn` | `immich-database-rw.immich.svc.cluster.local:5432` |
| `sonarqube-database` | `sonarqube` | 1 | 2 GiB, `longhorn` | `sonarqube-database-rw:5432` |

Immich uses the CloudNative VectorChord PostgreSQL image, preloads `vchord.so`, and creates the `vchord` and `earthdistance` extensions during initialization. It reads database credentials from `immich-db-secret`. The chart also enables Valkey with a 512 MiB Longhorn claim and machine-learning cache with a 5 GiB claim. The server's read-only external library at `/external-library` is separate from the managed library.

SonarQube enables its external JDBC connection to the CloudNativePG read/write Service and references the operator-generated `sonarqube-database-app` Secret for its password. A single CNPG instance is not database failover redundancy, even when its underlying Longhorn volume has two replicas.

Other applications, including Ghost and Umami, have their own database-related values and Secret references. Their per-application pages describe those integrations; they are not consumers of the two clusters above by default.

## Operating and recovering storage

For a Pending pod, check PVC binding before debugging the application. A Bound claim can still fail to mount because of node attachment, NFS reachability, permissions, or replica health. Media applications commonly run with UID/GID 1000, so filesystem ownership remains relevant even when Kubernetes reports the volume Bound.

```sh
kubectl get storageclass
kubectl get pvc -A
kubectl -n <namespace> describe pvc <claim>
kubectl -n <namespace> describe pod <pod>
kubectl -n longhorn-system get pods
kubectl get clusters.postgresql.cnpg.io -A
kubectl -n immich describe cluster immich-database
kubectl -n sonarqube get pods,service,pvc
```

Changing a chart's PVC template is not the same as changing an existing StatefulSet volume claim template; immutable-field failures need a reviewed migration. Keep the existing claim and data recovery path explicit. A `Retain` policy means deleting a claim can leave its backing volume behind; it is not permission to delete or reuse that volume blindly. The repository does not declare a complete, tested restore procedure for every application's data or a universal off-cluster database backup destination.

Sources: [Longhorn values](https://github.com/harish2k01/homelab-ops/blob/main/charts/longhorn/values.yaml), [NFS CSI values](https://github.com/harish2k01/homelab-ops/blob/main/charts/csi-driver-nfs/values.yaml), [media storage](https://github.com/harish2k01/homelab-ops/tree/main/infra/media), [Immich resources](https://github.com/harish2k01/homelab-ops/tree/main/manifests/immich), [Immich values](https://github.com/harish2k01/homelab-ops/blob/main/charts/immich/values.yaml), [SonarQube database](https://github.com/harish2k01/homelab-ops/blob/main/manifests/sonarqube/database.yaml), [SonarQube values](https://github.com/harish2k01/homelab-ops/blob/main/charts/sonarqube/values.yaml).
