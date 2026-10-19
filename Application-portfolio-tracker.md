# 📊 Portfolio Tracker

Portfolio Tracker's declared destination is **`portfolio-tracker`**, hostname **https://portfolio-tracker.k8s.harish2k01.xyz**. It combines a web app, PostgreSQL, login/session configuration, and SMTP. The live inventory did not contain application pods, Service, route, or claims in that namespace. Establish whether it has since been installed before diagnosing it as an application outage.

## Declared integration

Application `portfolio-tracker` selects the published chart and repository values. The intended web Service uses port 3000. Internal PostgreSQL 16 is enabled for database/user `portfolio_tracker`, with a 2Gi Longhorn data volume; external database mode is disabled.

`portfolio-tracker-app-secret` must supply `NEXTAUTH_SECRET` and may supply SMTP credentials. `portfolio-tracker-postgresql-secret` supplies the database password. `NEXTAUTH_URL`/`APP_BASE_URL` select the HTTPS hostname, and SMTP uses `smtp.mail.me.com:587`. These external Secret references are required inputs, not automatically populated credentials.

## Nothing appears at the hostname

```sh
kubectl -n argocd get application portfolio-tracker
kubectl get namespace portfolio-tracker
kubectl -n portfolio-tracker get deploy,statefulset,service,httproute,pvc
```

If the Application/namespace is absent, start with the application's registration/bootstrap path. A DNS/tunnel change cannot create a missing workload. If Argo CD has the Application without its resources, inspect source/render conditions before syncing. Confirm installation is intended rather than activating every staged Application as a workaround.

```sh
kubectl -n portfolio-tracker get secret portfolio-tracker-app-secret portfolio-tracker-postgresql-secret
kubectl -n portfolio-tracker get events --sort-by=.lastTimestamp
```

Missing Secrets can block pod startup. Check names/key delivery without publishing values. After installation, obtain generated names from the resource inventory above and inspect the failed pod/database endpoint; names should come from the installed chart, not a guessed absent deployment.

## Login or data fails after deployment

Session/redirect errors call for matching `NEXTAUTH_URL`/`APP_BASE_URL` with the route and preserving the session secret. DB errors call for PostgreSQL readiness, credentials, and the generated Service. An HTTP 200 login page does not establish completed migrations. Check application startup logs before retrying data-changing actions.

## Recovery prerequisites

Before enabling a previously used instance, locate its old PostgreSQL data/PV. Preserve database and authentication secrets and use the matching migration/version path. An empty new volume is a new instance, not recovery. [Live storage reference](Live-storage-reference) records claims/backups, and [Secrets](Secrets-and-identity) explains credential delivery.

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/portfolio-tracker.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/portfolio-tracker/values.yaml).
