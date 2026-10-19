# 🗄️ Storage and databases

Storage has three distinct jobs here: keeping an application's configuration,
sharing media and library files, and storing database state. This chapter explains
which backend serves each job and how to follow a failure from the consuming pod
to its claim, volume, and storage system. Exact claim/CSI mappings and addresses
are in [Live storage reference](Live-storage-reference).

## Two storage models

Longhorn supplies the default dynamic block-storage class. The checked-in default class uses ext4, two replicas, best-effort data locality, immediate binding, and a `Retain` reclaim policy. Application PVCs usually request `longhorn` explicitly. Replication provides storage redundancy; it does not replace a database-aware backup or protect against every deletion or application-level corruption.

A `weekly-filesystem-trim` Longhorn RecurringJob runs `filesystem-trim` at `45 4 * * 0` for the default recurring-job group, with concurrency two. The expression is interpreted by the controller's scheduling environment; this page does not assume an additional timezone override.

The NFS CSI controller and node plugin are active: controller 1/1 ready and node DaemonSet 4/4 ready. Its chart contains an inactive `nfs-csi` StorageClass example, but `storageClass.create: false` means the class is not created and it does not exist live. The example points to `10.10.10.253:/srv/nfs` with NFS 4.1; that is not the active server or mount policy. Static NFS PV/PVC pairs deliberately use `storageClassName: ""` and explicit `volumeName` binding, without dynamic provisioning.

| Dataset role | Claim / namespace | Binding and access |
| --- | --- | --- |
| Shared media | `media-vault-pvc` / `media` | Explicit PV, 1 TiB request, ReadWriteMany |
| Syncthing warehouse | `syncthing-warehouse-pvc` / `syncthing` | Explicit PV, 1 TiB request, ReadWriteMany |
| Immich managed library | `immich-library-pvc` / `immich` | Static NFS-backed library |
| Immich external library | `immich-external-library-pvc` / `immich` | Static NFS-backed external library, mounted read-only by the server |

All four static PVs use `nfs.csi.k8s.io`, `Retain`, and declared capacity 1 TiB, and all four claims were Bound. Exact mappings are:

| Claim | Active server and export | CSI handle | Container mount |
| --- | --- | --- | --- |
| `media/media-vault-pvc` | `10.10.10.104:/mnt/MasterPool/Vault` | `media-vault` | `/vault` in Bazarr/Bazarr4k, qBittorrent, Radarr/Radarr4k, Sonarr/Sonarr Anime |
| `syncthing/syncthing-warehouse-pvc` | `10.10.10.104:/mnt/Personal/Warehouse` | `syncthing-warehouse` | `/data/warehouse` |
| `immich/immich-library-pvc` | `10.10.10.104:/mnt/Personal/Warehouse/ImmichMetaData` | `immich-library` | `/data` |
| `immich/immich-external-library-pvc` | `10.10.10.104:/mnt/Personal/Warehouse` | `immich-external-media` | `/external-library`, read-only; claim/PV use ReadOnlyMany |

The static PVs have no explicit `mountOptions`. Negotiated NFS version/options, NAS-side export permissions, dataset quotas, and snapshots were not queried from the NAS or node mount tables. Separate PVCs and handles can refer to the same underlying export: Syncthing and Immich's external library share Warehouse, and the managed library lies beneath that hierarchy. PV capacity is a Kubernetes declaration; it does not reserve or enforce an NFS server-side quota.

## Live Longhorn topology and backup state

The storage nodes are `hermes` (`10.10.10.221`), `apollo` (`10.10.10.222`), and `athena` (`10.10.10.223`). Each stores replica data beneath `/var/lib/longhorn` on an XFS host filesystem. Provisioned application volumes use ext4: these are different layers. `zeus` is the control-plane node and is not a Longhorn storage node.

A PVC is the application's request; its PV identifies a provisioned volume, and `csi.volumeHandle` links to the Longhorn Volume object. That volume attaches to a consuming node while its replicas normally reside on two storage nodes. Host free space, application filesystem size, scheduled replica capacity, and actual stored bytes describe different things.

At the snapshot, **41 volumes were attached and healthy**. Two were detached with unknown robustness: the retained former Vault volume and RailWatch's backup claim between scheduled jobs. Detached/unknown alone is not evidence of corruption. All volumes requested two replicas. The three storage nodes and their disks were Ready and Schedulable. The additional `longhorn-static` StorageClass has live reclaim policy **Delete**, unlike the dynamic default class's Retain policy.

The default Longhorn BackupTarget has an empty URL and is unavailable, with message `backup target URL is empty`. One historical Backup object, `backup-7ea219dc049a4ad7`, records `Completed` from May 2026 for Tailscale state. That old record does not establish that its backup destination is accessible or restorable now. `backupTargetName: default` in the StorageClass does not establish an off-cluster destination. The weekly filesystem-trim job described above reclaims space; it is not a backup schedule.

## Dedicated PostgreSQL clusters

CloudNativePG manages **three live** `postgresql.cnpg.io/v1` Clusters. Immich and SonarQube are explicit manifests in this repository; PaperVault's Cluster is supplied by its application chart:

| Cluster | Namespace | Instances | Data PVC | Application connection |
| --- | --- | --- | --- | --- |
| `immich-database` | `immich` | 1 | 5 GiB, `longhorn` | `immich-database-rw.immich.svc.cluster.local:5432` |
| `papervault-database` | `papervault` | 1 | 5 GiB, `longhorn` | `papervault-database-rw.papervault.svc.cluster.local:5432` |
| `sonarqube-database` | `sonarqube` | 1 | 2 GiB, `longhorn` | `sonarqube-database-rw:5432` |

Immich uses the CloudNative VectorChord PostgreSQL image, preloads `vchord.so`, and creates the `vchord` and `earthdistance` extensions during initialization. It reads database credentials from `immich-db-secret`. The chart also enables Valkey with a 512 MiB Longhorn claim and machine-learning cache with a 5 GiB claim. The server's read-only external library at `/external-library` is separate from the managed library.

SonarQube enables its external JDBC connection to the CloudNativePG read/write Service and references the operator-generated `sonarqube-database-app` Secret for its password. A single CNPG instance is not database failover redundancy, even when its underlying Longhorn volume has two replicas.

PaperVault uses `ghcr.io/cloudnative-pg/postgresql:18.4-system-trixie` and initdb Secret reference `papervault-database-user`. Its object storage, Redis, and model caches have separate Longhorn claims. SonarQube's live PostgreSQL image is `ghcr.io/cloudnative-pg/postgresql:18.3-system-trixie`; Immich's is `ghcr.io/tensorchord/cloudnative-vectorchord:16.9-0.4.3`. All three clusters reported `Cluster in healthy state`, Ready=True, and one ready instance. Their primary data claims are `<cluster-name>-1`.

None of the three Clusters configures `spec.backup`, bootstrap recovery, or external recovery clusters. No CNPG Backup or ScheduledBackup objects existed, and no first recoverability point or successful-backup timestamp was reported. `ContinuousArchiving=True` alone does not establish an external WAL archive or point-in-time recovery. These are confirmed missing Kubernetes backup configurations; external backup tooling, NAS snapshots, manual dumps, and restore drills were not inspected.

Other applications have their own database persistence. Ghost's MySQL uses `ghost/data-ghost-mysql-0` (1 GiB), separate from its 2 GiB content claim. Umami uses `umami/data-umami-db-0` (1 GiB); Firefly III uses `firefly-iii/postgres-data-firefly-iii-postgres-0` (1 GiB), separate from its 1 GiB uploads claim. Uptime Kuma's database and application claims are each 2 GiB. They do not automatically consume a CNPG cluster.

## RailWatch database dumps

RailWatch has separate `railwatch-postgres-data` and `railwatch-postgres-backups` claims, each 2 GiB on Longhorn. Its `railwatch-postgres-backup` CronJob uses `postgres:18-alpine`, runs `0 3 * * *` with explicit timezone `Asia/Kolkata`, and last completed successfully at **03:00:14 IST on 19 October 2026**.

The job writes custom-format `pg_dump -Fc` archives under `/backups`, checks their archive listing using `pg_restore --list`, and removes matching dump files older than 14 days. Listing an archive is not a complete database restore test. The backup claim remains in the same cluster and Longhorn system as the source data. Off-cluster copies, retained archive contents, remaining filesystem capacity, and a full restore rehearsal were not verified.

## Operating and recovering storage

### A media or Immich pod cannot mount its library

For an Immich mount failure, inspect the actual claim, PV, and pod events together:

```sh
kubectl -n immich get pvc immich-library-pvc immich-external-library-pvc
kubectl get pv immich-library-pv immich-external-media-pv -o yaml
kubectl -n immich describe pod -l app.kubernetes.io/component=server
kubectl -n kube-system get daemonset csi-nfs-node
kubectl -n kube-system get deployment csi-nfs-controller
```

The claims should be Bound to the PV names above, with `server: 10.10.10.104` and the exact export paths in the mapping table. The node plugin should cover all four nodes; its absence on the consuming node can prevent mounts even while the claim is Bound. Use `kubectl -n immich get pods` to select the actual server pod if a chart label has changed.

An NFS timeout points toward server reachability, routing, export availability, or a node-side mount problem. Permission-denied errors point toward export/client authorization or filesystem UID/GID ownership. A read-only error under `/external-library` is expected for a write attempt: that claim and container mount intentionally provide read-only access. Do not recreate the claim to solve either category; doing so changes binding without repairing the export. For media applications, substitute namespace `media`, claim `media-vault-pvc`, PV `media-vault-pv`, and container path `/vault`.

### A Longhorn-backed application stays Pending or cannot attach

For Immich's database, follow the concrete claim-to-volume chain:

```sh
kubectl -n immich get pvc immich-database-1 -o wide
kubectl -n longhorn-system get volumes.longhorn.io pvc-efd17e58-5ee0-4d91-9f08-fd7646ac32af -o yaml
kubectl -n longhorn-system get nodes.longhorn.io
kubectl -n longhorn-system get replicas.longhorn.io
kubectl -n immich describe pod immich-database-1
```

The PVC should be Bound. For the running primary, expect the volume to be attached, robustness healthy, and two healthy running replicas on storage nodes. Check volume conditions, attachment node, replica `failedAt`, and storage-node/disk Ready and Schedulable conditions. Compare the pod's selected node with the volume attachment before interpreting database logs. A detached backup volume between CronJob runs is a different case from a database volume whose consuming pod is running.

If a node is unavailable, distinguish a temporary lost node from a permanently lost disk before considering a force-detach or replica cleanup. Record the volume handle, available replica paths, last known healthy timestamps, and the application writer state first. Replica removal, force attachment, and reclaim actions are recovery operations; this read-only reference does not prescribe them without establishing which copy remains authoritative.

### PostgreSQL is unhealthy or data must be restored

```sh
kubectl -n immich get cluster.postgresql.cnpg.io immich-database
kubectl -n immich describe cluster.postgresql.cnpg.io immich-database
kubectl -n immich get pod immich-database-1
kubectl -n immich logs immich-database-1 -c postgres --tail=100
kubectl -n immich get service immich-database-rw
kubectl get backups.postgresql.cnpg.io,scheduledbackups.postgresql.cnpg.io -A
```

The healthy snapshot has one ready instance, primary `immich-database-1`, Cluster phase `Cluster in healthy state`, and the read/write Service on port 5432. If the volume is healthy but CNPG is not Ready, inspect the Cluster events and PostgreSQL startup errors before treating the incident as storage loss. Check PaperVault and SonarQube through the equivalent names in the database table.

Before a database restore, identify an actual backup artifact, its timestamp and format, required PostgreSQL major version and extensions, credential references, and a destination claim with enough capacity. Immich needs the VectorChord/extension-compatible image as well as its media exports. None of the three CNPG clusters currently declares an operator-managed backup or recovery source, so a healthy status must not be used as evidence that a restore source exists. Preserve the original volume and test recovery into an isolated destination before directing the application to restored data.

For RailWatch, inspect `kubectl -n railwatch describe cronjob railwatch-postgres-backup` and `kubectl -n railwatch get jobs --sort-by=.metadata.creationTimestamp`. A recent successful job establishes dump-command completion and an archive-list check. It does not establish that a retained archive can fully restore the application; inspect the selected dump and rehearse restoration before replacing its database.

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
