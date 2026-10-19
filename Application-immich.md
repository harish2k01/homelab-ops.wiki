# 📷 Immich photo library

Immich is the photo/video application at **https://immich.k8s.harish2k01.xyz**, in namespace `immich`. Web requests, background jobs, photo bytes, and database records take different paths. A page that opens does not establish that uploads or search work.

## How requests become assets and jobs

```mermaid
flowchart LR
  User --> Route[Traefik / HTTPRoute immich]
  Route --> Server[immich-server:2283]
  Server --> DB[immich-database-rw:5432 / CNPG]
  Server --> Queue[immich-valkey:6379]
  Server --> ML[immich-machine-learning:3003]
  Server --> Library[Writable NFS library]
  Server --> External[Read-only external NFS library]
  ML --> Cache[Longhorn model cache]
```

CloudNativePG manages Cluster `immich-database`, database `immich`, and 5Gi Longhorn claim `immich-database-1`. Credentials are referenced through `immich-db-secret`. One database instance is declared, so no PostgreSQL replica is available to take over.

The server mounts its main library at `/data`. Main-library claim `immich-library-pvc` binds static NFS PV `immich-library-pv`: **10.10.10.104:/mnt/Personal/Warehouse/ImmichMetaData**. External-library claim `immich-external-library-pvc` binds `immich-external-media-pv`: **10.10.10.104:/mnt/Personal/Warehouse**, mounted read-only at `/external-library`. Existing files can be indexed without making the external source writable. The server uses UID/GID 1000, which must be allowed by NFS export permissions.

ML uses Longhorn PVC `immich-machine-learning` (5Gi) at `/cache`; downloaded models can refill it. Valkey uses `immich-valkey` (512Mi). Neither replaces original photos or PostgreSQL metadata. Library registrations/users/settings live in the database/UI, not merely in chart values.

## Login fails or requests return server errors

```sh
kubectl -n immich get deploy immich-server immich-valkey immich-machine-learning
kubectl -n immich get cluster immich-database
kubectl -n immich get endpointslice -l kubernetes.io/service-name=immich-database-rw
kubectl -n immich logs deployment/immich-server --tail=120
kubectl -n immich logs immich-database-1 -c postgres --tail=100
```

Expect a healthy primary and ready `-rw` endpoint. No endpoint means inspect CNPG/PVC recovery before changing credentials. Refused connections/timeouts suggest availability/networking; authentication failures suggest a database/Secret mismatch.

```sh
kubectl -n immich port-forward service/immich-server 2283:2283
```

Open `http://127.0.0.1:2283`. A working direct server with a failing hostname points to HTTPRoute `immich` and [Networking](Networking-and-access).

## Uploads fail, files disappear, or mounts fail

```sh
kubectl -n immich get pvc
kubectl get pv immich-library-pv immich-external-media-pv
kubectl -n immich describe deployment immich-server
kubectl -n immich get events --sort-by=.lastTimestamp
```

`Bound` means claim binding, not NFS availability. `FailedMount` points to the server/export, network, or CSI node path. Permission-denied uploads point to the writable main-library export and UID/GID 1000. Files missing only in the external library require comparing its UI-configured path with `/external-library` and the TrueNAS source files.

Verify the intended export is mounted before scanning/resuming jobs. An empty directory caused by a missing mount is not a new library to initialize. NFS free space must be checked on TrueNAS; static claim capacity is not a live free-space reading.

## Thumbnails, search, or jobs stay queued

```sh
kubectl -n immich logs deployment/immich-valkey --tail=100
kubectl -n immich logs deployment/immich-machine-learning --tail=100
kubectl -n immich get endpointslice -l kubernetes.io/service-name=immich-machine-learning
kubectl -n immich get pvc immich-machine-learning immich-valkey
```

Failed Valkey can stall background work while the web page works. ML download/full-cache errors affect inference. Confirm a ready ML endpoint on 3003, inspect Immich's Jobs screen, repair the dependency, and then retry affected jobs. Model cache can be rebuilt; original photos cannot be recovered from it.

## Recovery and backup boundary

Recover PostgreSQL and the main library from compatible restore points. Preserve external-library files independently and restore required Secrets before startup. Validate an original download, upload, asset counts, and a background job. A CNPG definition alone does not establish scheduled database backups. [Live storage reference](Live-storage-reference) records coverage; [Storage](Storage-and-databases) explains NFS/Longhorn failures. Replication is not a verified restore.

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/immich.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/immich/values.yaml).
- [Supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/immich).
