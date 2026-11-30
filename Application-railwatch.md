# 🚆 RailWatch

[RailWatch](https://github.com/harish2k01/railwatch) is a calendar-first commute planner for people who travel regularly by Indian Railways. It is deployed from the local chart `charts/railwatch` in this repository, into namespace `railwatch`, and served at `https://railwatch.k8s.harish2k01.xyz`.

| Resource | Purpose |
|---|---|
| `railwatch-frontend` Deployment | Next.js pages and the same-origin `/api/*` gateway; holds no credentials |
| `railwatch-backend` Deployment | Fastify API and the once-a-minute scheduler (an advisory lock keeps one scheduler active across replicas) |
| `railwatch-postgres` StatefulSet | PostgreSQL 18 on the 2 GiB Longhorn claim `railwatch-postgres-data` |
| `railwatch-migrate` Job | Argo CD sync hook running `prisma migrate deploy` with the release image |
| NetworkPolicies | Default deny; gateway → frontend → backend → PostgreSQL, plus outbound provider ports |

Sync waves order the rollout: PostgreSQL (`-2`), migrations (`-1`), then the app (`0`). One image serves both roles, chosen by `RAILWATCH_SERVICE`. Credentials come from an externally managed Secret (`POSTGRES_*`, `DATABASE_URL`, `APP_ENCRYPTION_KEY`, `CRON_SECRET`, `RATE_LIMIT_SALT`); the chart never creates it.

**There are no database backups right now.** The nightly `pg_dump` CronJob is disabled (`backup.enabled: false`) because its backup claim was never created. Re-enable it once a backup target exists.

## When the app is down or stale

```sh
kubectl -n railwatch get pods,svc,httproute
kubectl -n railwatch logs deploy/railwatch-backend --tail=100
kubectl -n railwatch get jobs --sort-by=.metadata.creationTimestamp
kubectl -n argocd get application railwatch
```

A failed `railwatch-migrate` Job blocks the sync before the app pods update: read its logs first. A healthy backend with stale train data points to the scheduler or the upstream data provider; look for scheduler lines in the backend log. Connection errors from the backend point to `railwatch-postgres` and the NetworkPolicies.

Sources: [chart and README](https://github.com/harish2k01/homelab-ops/tree/main/charts/railwatch), [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/railwatch.yaml), [RailWatch runners](Application-railwatch-gh-runner-scale-set).
