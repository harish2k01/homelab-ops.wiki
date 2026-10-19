# immich

Photo and video library with a Valkey dependency, machine-learning service, NFS library claims, and an operator-managed PostgreSQL cluster.

**Use:** In use.  
**Namespace:** `immich`. **Argo CD project:** `default`.

Application definition: [argocd-apps/immich.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/immich.yaml).

## Component and data flow

The supplied values deploy the Immich server, its machine-learning component, and
Valkey. Server configuration points to the Valkey service and the machine-learning
service. The main photo library uses `immich-library-pvc`; a second declared NFS
claim exposes an external library. Those claims are supplied by supporting
manifests rather than assumed to be automatically created by the upstream chart.

`manifests/immich/pgsql-cloudnative.yaml` declares the `immich-database`
CloudNativePG Cluster, with a separate sealed bootstrap credential. The database
operator and the application's database are different Applications/resources:
installing the operator provides the API and controller; the Cluster object
creates and manages this database. The HTTPRoute sends traffic through Traefik,
and the chart enables monitoring hooks for the Prometheus operator.

Photo bytes, PostgreSQL state, machine-learning cache, and Valkey state serve
different purposes. Their storage and backup requirements follow those roles;
the NFS library's availability does not establish PostgreSQL health.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | oci://ghcr.io/immich-app/immich-charts/immich | `path=.` | `0.13.1` | `immich` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `immich` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/immich` | `main` | `immich` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/immich/values.yaml

[charts/immich/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/immich/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `defaultPodOptions.securityContext.runAsUser` | `1000` |
| `defaultPodOptions.securityContext.runAsGroup` | `1000` |
| `defaultPodOptions.securityContext.fsGroup` | `1000` |
| `defaultPodOptions.securityContext.fsGroupChangePolicy` | `OnRootMismatch` |
| `controllers.main.containers.main.image.tag` | `v3.0.0` |
| `controllers.main.containers.main.env.TZ` | `Asia/Kolkata` |
| `controllers.main.containers.main.env.REDIS_HOSTNAME` | `{{ printf "%s-valkey" .Release.Name }}` |
| `controllers.main.containers.main.env.IMMICH_MACHINE_LEARNING_URL` | `{{ printf "http://%s-machine-learning:3003" .Release.Name }}` |
| `immich.metrics.enabled` | `True` |
| `immich.persistence.library.existingClaim` | `immich-library-pvc` |
| `valkey.enabled` | `True` |
| `valkey.controllers.main.containers.main.image.repository` | `docker.io/valkey/valkey` |
| `valkey.controllers.main.containers.main.image.tag` | `9.1-alpine@sha256:a35428eba9043cc0b79dbe54100f0c92784f2de00ad09b01182bfb1c5c83d1bd` |
| `valkey.controllers.main.containers.main.image.pullPolicy` | `IfNotPresent` |
| `valkey.persistence.data.enabled` | `True` |
| `valkey.persistence.data.size` | `512Mi` |
| `valkey.persistence.data.type` | `persistentVolumeClaim` |
| `valkey.persistence.data.accessMode` | `ReadWriteOnce` |
| `valkey.persistence.data.storageClass` | `longhorn` |
| `server.enabled` | `True` |
| `server.controllers.main.containers.main.image.repository` | `ghcr.io/immich-app/immich-server` |
| `server.controllers.main.containers.main.image.pullPolicy` | `IfNotPresent` |
| `server.controllers.main.containers.main.env.DB_PORT` | `5432` |
| `server.controllers.main.containers.main.env.DB_HOSTNAME` | `immich-database-rw.immich.svc.cluster.local` |
| `server.controllers.main.containers.main.env.DB_USERNAME.valueFrom.secretKeyRef.name` | `immich-db-secret` |
| `server.controllers.main.containers.main.env.DB_USERNAME.valueFrom.secretKeyRef.key` | `username` |
| `server.controllers.main.containers.main.env.DB_PASSWORD.valueFrom.secretKeyRef.name` | `immich-db-secret` |
| `server.controllers.main.containers.main.env.DB_PASSWORD.valueFrom.secretKeyRef.key` | `password` |
| `server.controllers.main.containers.main.env.DB_DATABASE_NAME` | `immich` |
| `server.persistence.external-library.enabled` | `True` |
| `server.persistence.external-library.existingClaim` | `immich-external-library-pvc` |
| `server.persistence.external-library.globalMounts[0].path` | `/external-library` |
| `server.persistence.external-library.globalMounts[0].readOnly` | `True` |
| `server.ingress.main.enabled` | `False` |
| `server.ingress.main.annotations.nginx.ingress.kubernetes.io/proxy-body-size` | `0` |
| `server.ingress.main.hosts[0].host` | `immich.local` |
| `server.ingress.main.hosts[0].paths[0].path` | `/` |
| `server.ingress.main.hosts[0].paths[0].service.identifier` | `main` |
| `machine-learning.enabled` | `True` |
| `machine-learning.controllers.main.containers.main.image.repository` | `ghcr.io/immich-app/immich-machine-learning` |
| `machine-learning.controllers.main.containers.main.image.pullPolicy` | `IfNotPresent` |
| `machine-learning.controllers.main.containers.main.env.TRANSFORMERS_CACHE` | `/cache` |
| `machine-learning.controllers.main.containers.main.env.HF_XET_CACHE` | `/cache/huggingface-xet` |
| `machine-learning.controllers.main.containers.main.env.MPLCONFIGDIR` | `/cache/matplotlib-config` |
| `machine-learning.persistence.cache.enabled` | `True` |
| `machine-learning.persistence.cache.size` | `5Gi` |
| `machine-learning.persistence.cache.type` | `persistentVolumeClaim` |
| `machine-learning.persistence.cache.accessMode` | `ReadWriteOnce` |
| `machine-learning.persistence.cache.storageClass` | `longhorn` |

</details>

## Disabled or unspecified features

The following feature switches are explicitly false in the supplied values:

<details><summary>Disabled feature switches</summary>

- `server.ingress.main.enabled`

</details>

<details><summary>Relevant fields with no repository override</summary>

- `server.ingress.main.tls`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| SealedSecret | `immich-db-secret` | Encrypted credential delivery; payload omitted. | [manifests/immich/immich-db-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/immich/immich-db-secret.yaml) |
| HTTPRoute | `immich` | Gateway: traefik/traefik-gateway; Backends: immich-server:2283; Hosts: immich.k8s.harish2k01.xyz | [manifests/immich/immich-traefik-route.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/immich/immich-traefik-route.yaml) |
| PersistentVolume | `immich-library-pv` | storageClassName: ; accessModes: ['ReadWriteMany']; persistentVolumeReclaimPolicy: Retain; Capacity: {'storage': '1Ti'}; CSI driver: nfs.csi.k8s.io | [manifests/immich/library-pv.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/immich/library-pv.yaml) |
| PersistentVolumeClaim | `immich-library-pvc` | storageClassName: ; accessModes: ['ReadWriteMany']; Capacity: {'storage': '1Ti'} | [manifests/immich/library-pvc.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/immich/library-pvc.yaml) |
| PersistentVolume | `immich-external-media-pv` | storageClassName: ; accessModes: ['ReadOnlyMany']; persistentVolumeReclaimPolicy: Retain; Capacity: {'storage': '1Ti'}; CSI driver: nfs.csi.k8s.io | [manifests/immich/media-pv.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/immich/media-pv.yaml) |
| PersistentVolumeClaim | `immich-external-library-pvc` | storageClassName: ; accessModes: ['ReadOnlyMany']; Capacity: {'storage': '1Ti'} | [manifests/immich/media-pvc.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/immich/media-pvc.yaml) |
| Cluster | `immich-database` | CloudNativePG PostgreSQL cluster; instances: 1; imageName: ghcr.io/tensorchord/cloudnative-vectorchord:16.9-0.4.3; storage: {'size': '5Gi', 'storageClass': 'longhorn'}; Bootstrap credential reference: immich-db-secret | [manifests/immich/pgsql-cloudnative.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/immich/pgsql-cloudnative.yaml) |

## Operations

```sh
argocd app get immich
argocd app diff immich
kubectl -n immich get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
