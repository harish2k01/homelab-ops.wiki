# 💰 Firefly III finance backend

Firefly III runs at **https://firefly.k8s.harish2k01.xyz** in namespace `firefly-iii`. It owns finance records and attachments. Luma runs in this namespace as a separate frontend Deployment/route; a Luma session error does not necessarily mean Firefly's database is down.

## Records, files, and automation

```mermaid
flowchart LR
  User --> Route[Traefik / firefly-iii route]
  Route --> App[firefly-iii:80 / container 8080]
  App --> DB[firefly-iii-cnpg-rw:5432]
  App --> Files[PVC firefly-iii-upload]
  Cron[firefly-iii-cron] --> App
  Luma[Luma frontend] --> App
```

The database is the CloudNativePG Cluster `firefly-iii-cnpg` (one instance, PostgreSQL 16, 2 GiB Longhorn claim `firefly-iii-cnpg-1`), reached at `firefly-iii-cnpg-rw:5432`. It has **no backups configured**; see [Storage and databases](Storage-and-databases). Attachments use `firefly-iii-upload` (1Gi) at `/var/www/html/storage/upload`. `firefly-iii-secret` supplies the application encryption key, database password, and cron token. Preserve the original encryption key with the backup; an unrelated replacement key is not a recovery.

CronJob `firefly-iii-cron` calls the internal cron endpoint on `0 3 * * *`. Its Kubernetes `timeZone` override is empty, so check cluster scheduling rather than assuming application's `TZ=Asia/Kolkata` also sets CronJob time. File cache/session drivers are selected; the Redis placeholder host is not an enabled Redis dependency. SMTP uses `smtp.mail.me.com:587`, built-in web authentication is selected, and `APP_URL` is the Firefly HTTPS hostname.

## Application is unavailable or initialization fails

```sh
kubectl -n firefly-iii get deploy firefly-iii
kubectl -n firefly-iii get clusters.postgresql.cnpg.io firefly-iii-cnpg
kubectl -n firefly-iii logs deployment/firefly-iii --tail=120
kubectl -n firefly-iii logs firefly-iii-cnpg-1 -c postgres --tail=100
kubectl -n firefly-iii get pvc firefly-iii-upload firefly-iii-cnpg-1
```

Expect one ready app, one ready database, and two Bound claims. Fix database startup/authentication failures before retrying initialization. A failed upgrade migration needs its exact error and a pre-upgrade backup; repeated version changes complicate recovery.

```sh
kubectl -n firefly-iii port-forward service/firefly-iii 8080:80
```

Check `http://127.0.0.1:8080/health`. If direct response works but HTTPS fails, inspect `kubectl -n firefly-iii get httproute firefly-iii -o yaml` and [Networking](Networking-and-access).

## Recurring jobs do not run

```sh
kubectl -n firefly-iii get cronjob firefly-iii-cron
kubectl -n firefly-iii get jobs --sort-by=.metadata.creationTimestamp
kubectl -n firefly-iii logs -l job-name=REPLACE_WITH_JOB_NAME --tail=100
```

Copy the relevant job name from the second command into the last. `LAST SCHEDULE` distinguishes unscheduled work from a failed run. HTTP authentication errors point to the cron token; timeouts point to service/readiness. Check Firefly's automation configuration and resulting records before manually invoking another run, avoiding duplicate financial actions.

## Luma fails while Firefly works

```sh
kubectl -n firefly-iii get deploy luma
kubectl -n firefly-iii logs deployment/luma --tail=100
kubectl -n firefly-iii get httproute luma -o yaml
```

Luma uses `luma.k8s.harish2k01.xyz` and Service `luma:80`. Investigate its frontend/API integration and session handling when Firefly works directly. Its implementation belongs to Luma's application repository.

## Restore requirements

Restore consistent PostgreSQL data, uploads, and original encryption/credential Secret together. Verify balances, history, an attachment, login, and scheduled jobs before normal use. Longhorn persistence is not proof of a database-consistent backup; [Live storage reference](Live-storage-reference) records actual coverage.

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/firefly-iii.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/firefly-iii/values.yaml).
- [Supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/charts/firefly-iii).
