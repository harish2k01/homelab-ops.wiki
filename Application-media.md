# 🗂️ Shared media infrastructure

The `media` Argo Application applies the Kustomize folder **charts/media**. It holds the two things every media app shares:

- the NAS library volume: PV **media-vault-pv** → PVC **media/media-vault-pvc** → NFS **10.10.10.104:/mnt/MasterPool/Vault**
- the **media-postgres** CloudNativePG cluster, which stores the media apps' databases

## The library volume

The volume is **1 TiB**, **ReadWriteMany**, explicitly bound by `volumeName`, with an empty `storageClassName` and **Retain** reclaim policy. Every media app mounts it at `/vault`. Their small per-app Longhorn claims are separate; a healthy config claim does not prove the shared library is mounted.

## The media database

`media-postgres` runs **2 instances** (PostgreSQL 16, 4 GiB Longhorn volume each). Clients connect to `media-postgres-rw.media.svc.cluster.local`. Each app has its own login role, delivered as the sealed Secret `media-postgres-<app>`:

| App | Databases |
|---|---|
| Sonarr, Sonarr anime, Radarr, Radarr 4K, Prowlarr | `<app>-main` and `<app>-log` |
| Bazarr, Bazarr 4K, Seerr | `<app>` |

Library state, history, indexer and download-client settings therefore live in PostgreSQL, not on the apps' Longhorn claims. Those claims keep `config.xml`, logs and the apps' own backup zips. **The database has no backups configured yet**; see [Storage and databases](Storage-and-databases).

## When several media apps fail together

```sh
kubectl -n argocd describe application media
kubectl get pv media-vault-pv
kubectl -n media get pvc media-vault-pvc
kubectl -n media get clusters.postgresql.cnpg.io media-postgres
kubectl -n media get pods -o wide
kubectl -n media get events --sort-by=.lastTimestamp
```

Expect the PV and claim to be Bound to each other, and the database cluster to report `Cluster in healthy state` with a ready primary. Mount failures in every consumer point to the NFS export or [NFS CSI](Application-csi-driver-nfs). Database connection errors in every consumer point to `media-postgres` ([CloudNativePG](Application-cloudnative-pg)). If only one app fails, inspect that pod's mount paths, UID/GID and its own database role instead of changing the shared resources.

## When Argo reports a Kustomize or ownership problem

```sh
kubectl kustomize charts/media
argocd app diff media
```

Run the render command from the repository root. The PVC, database and Secrets live in `media`, and the PV is cluster-scoped.

Before any PV/PVC rebinding, identify every consumer and take a NAS snapshot. Retain protects the export from automatic reclamation after claim deletion, but does not preserve the claim binding. Removing `argocd-apps/media.yaml` would delete the database cluster and its volumes; the PR preview flags that as **Deletes data**.

Sources: [charts/media](https://github.com/harish2k01/homelab-ops/tree/main/charts/media), [media guide](Media-services), [storage reference](Live-storage-reference).
