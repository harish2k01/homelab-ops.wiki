# 🐘 CloudNativePG

CloudNativePG is the PostgreSQL operator, deployed as `cloudnative-pg` in namespace `cloudnative-pg`. Its cluster-wide controller and admission webhook manage database Cluster resources in application namespaces. Installing the operator does not create an application database by itself.

It manages five Clusters: **firefly-iii/firefly-iii-cnpg**, **immich/immich-database**, **media/media-postgres** (two instances, used by the media apps), **sonarqube/sonarqube-database** and **umami/umami-cnpg**. The others have one instance each, all on Longhorn. None has backups configured; the table in [Storage and databases](Storage-and-databases) lists sizes and images. The `-rw` Service points applications at the writable primary; `-ro`/replica discovery should not be substituted for writes.

## When an application cannot connect to PostgreSQL

```sh
kubectl -n immich get cluster immich-database
kubectl -n immich describe cluster immich-database
kubectl -n immich get pods,svc,pvc
kubectl -n sonarqube get cluster sonarqube-database
kubectl -n sonarqube get pods,svc,pvc
kubectl -n media get cluster media-postgres
kubectl get clusters.postgresql.cnpg.io -A
```

Start in the application's namespace, not the operator namespace. Check readyInstances/currentPrimary, database pod events, and ready endpoints for the `-rw` Service. A Pending PVC belongs to storage diagnosis; authentication failure with a ready endpoint belongs to database/user Secret alignment. Do not expose Secret values while comparing references.

## When database reconciliation or admission fails

```sh
kubectl -n cloudnative-pg get deployment cloudnative-pg
kubectl -n cloudnative-pg get service cnpg-webhook-service
kubectl -n cloudnative-pg logs deployment/cloudnative-pg --tail=100
kubectl get clusters.postgresql.cnpg.io -A
```

A webhook error while applying a Cluster is different from a database startup failure. Repair the operator/webhook before repeatedly retrying the manifest.

All three are single-instance databases: Longhorn replicas do not provide a second PostgreSQL primary or point-in-time recovery. The live storage reference records no CNPG Backup/ScheduledBackup coverage. Before recovery, establish an actual usable database backup; deleting a PVC to trigger recreation loses database state.

Sources: [operator values](https://github.com/harish2k01/homelab-ops/blob/main/charts/cloudnative-pg/values.yaml), [database/storage reference](Live-storage-reference).
