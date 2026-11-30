# 🗄️ Live storage reference

> **Changed since this snapshot (checked 1 December 2026):**
> - Nodes run Talos v1.14.7 and Kubernetes v1.37.3.
> - Argo CD has 66 Applications: the root `argocd-apps` plus 65 children, all Synced and Healthy. Merging to `main` deploys; see [GitOps workflows](GitOps-workflows).
> - 45 Bound PVCs (41 Longhorn). The released former Vault volume and `railwatch-postgres-backups` no longer exist, and the RailWatch dump CronJob is disabled.
> - Databases: five CNPG Clusters (Firefly III, Immich, media, SonarQube, Umami), none with backups. Longhorn still has no backup target. Current detail is in [Storage and databases](Storage-and-databases).

Snapshot: **19 October 2026 (IST)**, read-only queries against Kubernetes context `admin@olympus`. Kubernetes API objects and controller status describe this snapshot; they do not prove file contents, usable backups, or a completed restore test. Repository Applications are treated as the operating configuration, with HashiCorp Vault and External Secrets Operator identified as exceptions by the operator.

Infrastructure addresses, paths, claim names, and volume handles are included for debugging. Credential values, private keys, Secret data, and password-bearing connection URLs are excluded. No Secret objects were read for this audit.

## Nodes and storage placement

| Node | Internal IP | Role / hardware classification | CPU / memory capacity | Storage role |
| --- | --- | --- | --- | --- |
| `zeus` | `10.10.10.220` | Control plane, KVM | 2 CPUs / 3.80 GiB | No Longhorn storage node |
| `hermes` | `10.10.10.221` | Worker, bare metal | 8 CPUs / 14.53 GiB | Longhorn and SMART |
| `apollo` | `10.10.10.222` | Worker, KVM | 8 CPUs / 9.69 GiB | Longhorn; physical host disk outside node SMART coverage |
| `athena` | `10.10.10.223` | Worker, bare metal | 4 CPUs / 15.48 GiB | Longhorn and SMART |

All four nodes were Ready and reported Kubernetes `v1.35.6`, Talos `v1.13.0`, kernel `6.18.24-talos`, and containerd `2.2.3`. Hypervisor classification comes from `feature.node.kubernetes.io/cpu-model.hypervisor`; CPU capacity is logical CPU capacity, not a processor-model inventory.

Longhorn uses the filesystem path `/var/lib/longhorn` on each of its three storage nodes. The host filesystem reports XFS; the provisioned application volumes use ext4. These are different layers.

| Longhorn node | Host filesystem | Maximum | Available at snapshot | Scheduled logical replica capacity |
| --- | --- | --- | --- | --- |
| `apollo` | `xfs` | 125.79 GiB | 90.62 GiB | 65.12 GiB |
| `athena` | `xfs` | 221.31 GiB | 100.78 GiB | 84.62 GiB |
| `hermes` | `xfs` | 117.03 GiB | 58.79 GiB | 83.75 GiB |

Each node and disk was Ready and Schedulable. Available bytes are runtime free-space readings, while scheduled capacity is logical replica allocation; neither is the sum of PVC requests alone. Two volume replicas consume capacity on two nodes.

## Storage classes

| Class | Provisioner | Reclaim | Expansion / binding | Important parameters |
| --- | --- | --- | --- | --- |
| `longhorn` (default) | `driver.longhorn.io` | Retain | Enabled / Immediate | ext4, 2 replicas, best-effort locality, V1 data engine, default recurring-job group |
| `longhorn-static` | `driver.longhorn.io` | Delete | Enabled / Immediate | Existing Longhorn-volume import class; not the dynamic default |

**No `nfs-csi` StorageClass exists live.** The checked-in NFS values set `storageClass.create: false`. Its inactive example points to `10.10.10.253:/srv/nfs` with NFS 4.1; that is not the server or mount policy of the four active static NFS PVs below. NFS CSI itself is running: controller 1/1 ready, node DaemonSet 4/4 ready.

## Static NFS mapping

All four PVs use `nfs.csi.k8s.io`, `Retain`, explicit claim binding, empty storage class, and declared capacity `1Ti`. All were Bound. Kubernetes capacity is a declaration, not a server-side export quota.

| Namespace / claim | PV | Server and export | CSI volumeHandle | Access / application mount |
| --- | --- | --- | --- | --- |
| `immich/immich-external-library-pvc` | `immich-external-media-pv` | `10.10.10.104:/mnt/Personal/Warehouse` | `immich-external-media` | ROX; Immich `/external-library`, read-only mount |
| `immich/immich-library-pvc` | `immich-library-pv` | `10.10.10.104:/mnt/Personal/Warehouse/ImmichMetaData` | `immich-library` | RWX; Immich `/data` |
| `media/media-vault-pvc` | `media-vault-pv` | `10.10.10.104:/mnt/MasterPool/Vault` | `media-vault` | RWX; media applications `/vault` |
| `syncthing/syncthing-warehouse-pvc` | `syncthing-warehouse-pv` | `10.10.10.104:/mnt/Personal/Warehouse` | `syncthing-warehouse` | RWX; Syncthing `/data/warehouse` |

The live static PVs have no explicit `mountOptions`. Negotiated NFS version, `rsize`/`wsize`, and server-side export permissions were not queried from node mount tables or the NAS. Do not transfer the inactive class example’s `nfsvers=4.1` assumption to these PVs.

The media claim is mounted by Bazarr, Bazarr4k, qBittorrent, Radarr, Radarr4k, Sonarr, and Sonarr Anime. Prowlarr and Seerr have separate configuration claims and do not need this shared mount. Immich and Syncthing share the Warehouse export through separate CSI handles and claims; separate PVCs do not imply separate underlying datasets. The Immich managed library is a subdirectory of that Warehouse hierarchy.

## Complete Longhorn claim / volume map

There were **46 Bound PVCs** in total: 42 Longhorn claims and four NFS claims. The PV list contained one additional retained, Released Vault volume. Longhorn reported **43 volumes: 41 attached/healthy and two detached/unknown**. Attached volume health is controller-reported storage health, not a filesystem or database consistency test.

| Namespace / claim | Requested PV capacity | PV = CSI handle | Attach node / health | Replica nodes and runtime state |
| --- | --- | --- | --- | --- |
| `adguard-home/adguard-home-data` | 512Mi | `pvc-25ea0cb5-b0ca-4459-a939-9af175f26619` | `athena` / healthy | `apollo:running`, `athena:running` |
| `firefly-iii/firefly-iii-upload` | 1Gi | `pvc-266289c2-e3f1-4c49-a09d-b006ec867c56` | `athena` / healthy | `apollo:running`, `athena:running` |
| `firefly-iii/postgres-data-firefly-iii-postgres-0` | 1Gi | `pvc-90c1ff52-6a6a-489c-be95-cf41f50bd69d` | `athena` / healthy | `apollo:running`, `athena:running` |
| `ghost/data-ghost-mysql-0` | 1Gi | `pvc-a39090bd-148f-4102-8477-848dbf7a7c57` | `hermes` / healthy | `apollo:running`, `hermes:running` |
| `ghost/ghost` | 2Gi | `pvc-44cd0312-870d-4d53-8c36-92d5eb4402e7` | `hermes` / healthy | `athena:running`, `hermes:running` |
| `hashicorp-vault/data-vault-0 (Released PV; claim deleted)` | 2Gi | `pvc-3566020a-f4eb-4e93-bf45-a35c01cc937a` | `detached` / unknown | `athena:stopped`, `hermes:stopped` |
| `homepage/homepage` | 128Mi | `pvc-765cd691-c0bf-43c0-bf98-13cbc2597542` | `athena` / healthy | `apollo:running`, `athena:running` |
| `immich/immich-database-1` | 5Gi | `pvc-efd17e58-5ee0-4d91-9f08-fd7646ac32af` | `athena` / healthy | `apollo:running`, `athena:running` |
| `immich/immich-machine-learning` | 5Gi | `pvc-7dc38dfb-6ec4-43b5-834f-c43d10ecd291` | `athena` / healthy | `apollo:running`, `athena:running` |
| `immich/immich-valkey` | 512Mi | `pvc-5305afb1-b9c9-465b-8a2b-34bf76babc36` | `athena` / healthy | `apollo:running`, `athena:running` |
| `media/bazarr` | 128Mi | `pvc-3f3831e7-80af-473b-a53f-2e03e55d5af9` | `athena` / healthy | `apollo:running`, `athena:running` |
| `media/bazarr4k` | 128Mi | `pvc-04e7a1d0-da60-4c3f-acce-c7049ac758c8` | `athena` / healthy | `athena:running`, `hermes:running` |
| `media/prowlarr` | 256Mi | `pvc-7d46c350-bf68-4dda-a9fc-5b7bcddcf776` | `athena` / healthy | `athena:running`, `hermes:running` |
| `media/qbittorrent` | 128Mi | `pvc-aed5ae4b-7ecd-4b6c-9d70-9741450626c0` | `hermes` / healthy | `apollo:running`, `hermes:running` |
| `media/radarr` | 512Mi | `pvc-8fb7b5f3-dd24-4644-be96-851d6f371771` | `athena` / healthy | `athena:running`, `hermes:running` |
| `media/radarr4k` | 512Mi | `pvc-b43b853b-42c3-4776-9eec-f2b30f490296` | `athena` / healthy | `apollo:running`, `athena:running` |
| `media/seerr` | 128Mi | `pvc-7a8c870b-eba3-48ab-a071-f21a5fb59f76` | `athena` / healthy | `apollo:running`, `athena:running` |
| `media/sonarr` | 512Mi | `pvc-aab7de24-0c8c-4e68-af40-068cbc7c96ca` | `athena` / healthy | `apollo:running`, `athena:running` |
| `media/sonarranime` | 512Mi | `pvc-d00bf8d9-3e0d-4472-94e0-6f4b7ecf4c08` | `athena` / healthy | `apollo:running`, `athena:running` |
| `monitoring/alertmanager-kube-prometheus-stack-alertmanager-db-alertmanager-kube-prometheus-stack-alertmanager-0` | 1Gi | `pvc-c0847f04-9b8b-4f39-ae94-e41183535dc7` | `hermes` / healthy | `apollo:running`, `hermes:running` |
| `monitoring/data-uptime-kuma-db-0` | 2Gi | `pvc-0b24684b-ff4c-439a-b845-c304040ae341` | `athena` / healthy | `athena:running`, `hermes:running` |
| `monitoring/kube-prometheus-stack-grafana` | 2Gi | `pvc-b28f92a4-f7a6-4ad4-9722-9067701cdd53` | `athena` / healthy | `apollo:running`, `athena:running` |
| `monitoring/prometheus-kube-prometheus-stack-prometheus-db-prometheus-kube-prometheus-stack-prometheus-0` | 20Gi | `pvc-0965f784-ce9e-4f75-8bc8-b03d854efad9` | `hermes` / healthy | `athena:running`, `hermes:running` |
| `monitoring/scrutiny-influxdb` | 2Gi | `pvc-2ea36894-543c-444f-a926-51e519c89444` | `athena` / healthy | `apollo:running`, `athena:running` |
| `monitoring/scrutiny-scrutiny` | 1Gi | `pvc-96a02e88-4ded-407c-ae18-dd1495d20a88` | `athena` / healthy | `apollo:running`, `athena:running` |
| `monitoring/speedtest-tracker` | 1Gi | `pvc-879da552-5ebd-4c27-a90a-7bcca95d5a71` | `athena` / healthy | `athena:running`, `hermes:running` |
| `monitoring/storage-loki-0` | 5Gi | `pvc-3db1820f-08db-4d93-861a-e7439c47ea44` | `athena` / healthy | `apollo:running`, `athena:running` |
| `monitoring/uptime-kuma` | 2Gi | `pvc-75f0b9cf-76a7-4717-b17a-5b45c503f86c` | `athena` / healthy | `apollo:running`, `athena:running` |
| `papervault/data-papervault-object-storage-0` | 20Gi | `pvc-4c1bc0f1-d003-4ca2-891d-9d2176d64ec7` | `hermes` / healthy | `apollo:running`, `hermes:running` |
| `papervault/data-papervault-redis-0` | 2Gi | `pvc-793c92e8-55b1-43d2-9336-33e625caf056` | `hermes` / healthy | `athena:running`, `hermes:running` |
| `papervault/models-papervault-embeddings-0` | 4Gi | `pvc-751a0958-70fe-4c97-aa89-7a5359d9d121` | `apollo` / healthy | `apollo:running`, `hermes:running` |
| `papervault/models-papervault-model-0` | 15Gi | `pvc-c33b7775-9808-4341-a0b6-076fbf4f0635` | `hermes` / healthy | `athena:running`, `hermes:running` |
| `papervault/models-papervault-reranker-0` | 4Gi | `pvc-ddc68f2c-419f-4169-95d4-3d2c41b0250e` | `apollo` / healthy | `apollo:running`, `athena:running` |
| `papervault/papervault-database-1` | 5Gi | `pvc-86335a96-04e5-4c54-815a-7b1513a06db4` | `hermes` / healthy | `apollo:running`, `hermes:running` |
| `railwatch/railwatch-postgres-backups` | 2Gi | `pvc-c544327c-8cad-4601-9baf-92ae2bd6f196` | `detached` / unknown | `apollo:stopped`, `athena:stopped` |
| `railwatch/railwatch-postgres-data` | 2Gi | `pvc-2e8dcee1-5a78-4881-ab06-2d7b20342fd1` | `hermes` / healthy | `athena:running`, `hermes:running` |
| `sonarqube/sonarqube-database-1` | 2Gi | `pvc-efe0971e-268c-43ab-8a89-844f87ebd166` | `athena` / healthy | `athena:running`, `hermes:running` |
| `sonarqube/sonarqube-sonarqube` | 2Gi | `pvc-3488a65f-89b5-4614-836a-eff0edd2ae5f` | `hermes` / healthy | `athena:running`, `hermes:running` |
| `syncthing/syncthing` | 512Mi | `pvc-a2f2f021-7dd9-4c0a-ae89-74d8988a47f7` | `athena` / healthy | `athena:running`, `hermes:running` |
| `tailscale/state-tailscale-0` | 128Mi | `pvc-60313678-ef8e-46b2-a655-e485234293ac` | `hermes` / healthy | `athena:running`, `hermes:running` |
| `tailscale/state-tailscale-1` | 128Mi | `pvc-f58a43a5-60de-46dc-bb65-d0e96b71db2d` | `athena` / healthy | `apollo:running`, `athena:running` |
| `umami/data-umami-db-0` | 1Gi | `pvc-bc4b431e-b819-45a2-8ef1-9f3542300848` | `hermes` / healthy | `apollo:running`, `hermes:running` |
| `vaultwarden/vaultwarden` | 128Mi | `pvc-f91e2893-fe13-4022-aea1-d42dcba18215` | `hermes` / healthy | `athena:running`, `hermes:running` |

Replica runtime states were read again while preparing this table; node placement can change independently of the earlier volume snapshot. All volumes request two replicas. The two detached/unknown volumes are:

- `pvc-3566020a-f4eb-4e93-bf45-a35c01cc937a`: retained 2 GiB PV formerly bound to `hashicorp-vault/data-vault-0`, now Released. This matches Vault being outside the current actively used application set. It has not been deleted by this audit.
- `pvc-c544327c-8cad-4601-9baf-92ae2bd6f196`: 2 GiB Bound `railwatch/railwatch-postgres-backups`, detached between scheduled backup jobs. Detached/unknown is not by itself evidence of corruption.

## Database services and recovery boundaries

| CNPG cluster / namespace | Primary / ready instances | Data claim | Read/write service | Image |
| --- | --- | --- | --- | --- |
| `immich-database` / `immich` | `immich-database-1`, 1/1 | `immich-database-1`, 5 GiB | `immich-database-rw.immich.svc.cluster.local:5432` (`10.110.80.72`) | `ghcr.io/tensorchord/cloudnative-vectorchord:16.9-0.4.3` |
| `papervault-database` / `papervault` | `papervault-database-1`, 1/1 | `papervault-database-1`, 5 GiB | `papervault-database-rw.papervault.svc.cluster.local:5432` (`10.100.163.227`) | `ghcr.io/cloudnative-pg/postgresql:18.4-system-trixie` |
| `sonarqube-database` / `sonarqube` | `sonarqube-database-1`, 1/1 | `sonarqube-database-1`, 2 GiB | `sonarqube-database-rw.sonarqube.svc.cluster.local:5432` (`10.97.183.100`) | `ghcr.io/cloudnative-pg/postgresql:18.3-system-trixie` |

All three reported `Cluster in healthy state` and Ready=True. All use Longhorn and `bootstrap.initdb`; none configures bootstrap recovery or external recovery clusters. No live Cluster has `spec.backup`, and the API returned zero CNPG Backup or ScheduledBackup objects. No first recoverability point or successful-backup timestamp was reported. A `ContinuousArchiving=True` status alone does not establish an external archive, point-in-time recovery, or a usable backup destination.

RailWatch has an independent PostgreSQL dump CronJob, `railwatch-postgres-backup`, scheduled `0 3 * * *` with explicit timezone `Asia/Kolkata`. Its last successful run completed **19 October 2026 at 03:00:14 IST**. It uses `pg_dump -Fc`, verifies the dump’s archive listing with `pg_restore --list`, writes `/backups/railwatch-<UTC timestamp>.dump` on the 2 GiB backup claim, and removes matching dumps older than 14 days using `find -mtime +14 -delete`. Listing an archive is not a full restore test; this Longhorn-backed backup claim is in the same cluster/storage system as its 2 GiB data claim. No off-cluster copy or restore rehearsal was verified.

## Backup status at this snapshot

- Longhorn default BackupTarget: URL empty, `available: false`, with condition message `backup target URL is empty`. One historical Backup object, `backup-7ea219dc049a4ad7`, created on 19 May 2026, records `Completed` for Tailscale state. Current target reachability, retained backup bytes, and restore viability were not established by that old API record.
- Longhorn recurring job `weekly-filesystem-trim`: `filesystem-trim`, cron `45 4 * * 0`, concurrency 2, group `default`. This is space reclamation, not a snapshot or backup job. No additional timezone is declared in that resource.
- The three CNPG databases have no configured operator backup destination or schedules.
- RailWatch has verified dump-job completion and an in-cluster dump archive claim. Archive file contents, restore correctness, NAS snapshots, external backup jobs, and off-cluster retention were not independently tested.

## Reproduce the read-only checks

```sh
kubectl --context admin@olympus get nodes -o wide
kubectl --context admin@olympus get storageclass
kubectl --context admin@olympus get pvc -A
kubectl --context admin@olympus get pv
kubectl --context admin@olympus -n longhorn-system get volumes.longhorn.io
kubectl --context admin@olympus -n longhorn-system get replicas.longhorn.io
kubectl --context admin@olympus -n longhorn-system get nodes.longhorn.io
kubectl --context admin@olympus -n longhorn-system get backuptargets.longhorn.io,recurringjobs.longhorn.io
kubectl --context admin@olympus get clusters.postgresql.cnpg.io,backups.postgresql.cnpg.io,scheduledbackups.postgresql.cnpg.io -A
kubectl --context admin@olympus -n railwatch get cronjob railwatch-postgres-backup
```

For current topology and reasoning, see [Storage and databases](Storage-and-databases), [Physical SSD monitoring](Physical-SSD-monitoring), and the per-application pages. Source configuration: [Longhorn](https://github.com/harish2k01/homelab-ops/blob/main/charts/longhorn/values.yaml), [NFS CSI](https://github.com/harish2k01/homelab-ops/blob/main/charts/csi-driver-nfs/values.yaml), [static media storage](https://github.com/harish2k01/homelab-ops/tree/main/charts/media), [Immich manifests](https://github.com/harish2k01/homelab-ops/tree/main/charts/immich), [SonarQube database](https://github.com/harish2k01/homelab-ops/blob/main/charts/sonarqube/database.yaml).
