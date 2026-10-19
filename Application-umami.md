# 📊 Umami analytics

Umami serves analytics at **https://umami.harish2k01.xyz**, namespace **`umami`**. Websites send tracking events; the UI reads those events from PostgreSQL. A reachable dashboard does not prove that a site's script is collecting traffic.

## Collection and database path

HTTPRoute `umami` → Service `umami:3000` → Deployment `umami` → PostgreSQL Service `umami-db:5432`. StatefulSet `umami-db` stores database `umami` on Longhorn claim `data-umami-db-0` (1Gi), mounted at `/var/lib/postgresql/data`. Credentials come from `umami-postgresql-secret`. Internal PostgreSQL is enabled; external database mode is disabled.

Website IDs, domains, users, and application settings live in Umami's database/UI. Installing the chart does not insert a tracking script into every site. Cloudflare/access rules must allow intended browser collection requests: an auth redirect instead of the script/API response is visible in the site's browser network panel.

## Analytics stop arriving while the dashboard works

Check the affected site's actual script URL and website ID. In developer tools, inspect script/event requests to `umami.harish2k01.xyz`, noting errors, redirects, consent, and ad-blocker behavior. A blocked browser request will not be fixed by restarting PostgreSQL.

```sh
kubectl -n umami logs deployment/umami --tail=150
kubectl -n umami get statefulset umami-db
kubectl -n umami logs statefulset/umami-db --tail=100
```

Database authentication/migration/write errors can stop collection while a frontend page loads. Match server logs to one test page view, then verify the correct website and time range in the UI.

## Login or the whole site fails

```sh
kubectl -n umami get deployment umami
kubectl -n umami get pvc data-umami-db-0
kubectl -n umami get endpointslice -l kubernetes.io/service-name=umami-db
kubectl -n umami port-forward service/umami 3000:3000
```

Open `http://127.0.0.1:3000`. A ready database endpoint and working direct UI shift diagnosis to HTTPRoute `umami` and [Networking](Networking-and-access). No database endpoint shifts it to database readiness/storage. Resetting user accounts does not fix missing endpoints.

## Restore and history

PostgreSQL stores analytics history and application accounts/settings. Restore a consistent backup and required credential/application Secrets, then validate a historical report and new test event. The web image can be recreated but is not an analytics backup. [Live storage reference](Live-storage-reference) records available backup coverage.

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/umami.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/umami/values.yaml).
- [Supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/umami).
