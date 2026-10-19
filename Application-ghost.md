# 👻 Ghost publishing

Ghost serves the blog at **https://harish2k01.in**. Three components run in namespace `ghost`: the `ghost` web Deployment, `ghost-mysql` StatefulSet, and `ghost-activitypub` proxy. The blog can remain readable while email or federation is broken, so diagnose these paths separately.

## How the blog is put together

```mermaid
flowchart LR
  Browser --> Route[Traefik / HTTPRoute ghost]
  Route --> Web[ghost:2368]
  Route --> AP[ghost-activitypub:8080]
  AP --> Hosted[ap.ghost.org]
  Web --> DB[ghost-mysql:3306]
  Web --> Content[PVC ghost / content]
  Web --> SMTP[smtp.gmail.com:587]
```

The canonical Ghost `url` is `https://harish2k01.in`; changing a route hostname alone does not change generated links. ActivityPub requests go to the dedicated proxy, whose upstream is Ghost's hosted `https://ap.ghost.org`. That upstream can fail independently of posts and images.

The chart runs Ghost as UID/GID 1000 and uses a Recreate rollout with one replica. A short outage during pod replacement is expected. SMTP uses `smtp.gmail.com:587`, with its password from `ghost-secret`. MySQL credentials come from `ghost-mysql-secret`; supporting Sealed Secrets manifests deliver both Secrets.

Content and images live at `/var/lib/ghost/content` on Longhorn PVC `ghost` (2Gi). Posts, members, settings, and relational state live on `data-ghost-mysql-0` (1Gi), mounted at `/var/lib/mysql`. These are two parts of one site. Newsletter, membership, integration, and social-account setup also needs checking in Ghost's UI; installation alone does not establish that state.

## Blog is down or returns a gateway error

```sh
kubectl -n ghost get deploy ghost ghost-activitypub
kubectl -n ghost get statefulset ghost-mysql
kubectl -n ghost get endpointslice -l kubernetes.io/service-name=ghost
kubectl -n ghost logs deployment/ghost --tail=100
kubectl -n ghost logs statefulset/ghost-mysql --tail=100
kubectl -n ghost get httproute ghost -o yaml
```

Expect a ready Ghost endpoint on 2368 and one ready MySQL replica. Missing endpoints point to readiness; database errors point to MySQL startup, credentials, or storage. If both are healthy, check route `Accepted`/`ResolvedRefs` conditions and [Networking](Networking-and-access).

```sh
kubectl -n ghost port-forward service/ghost 2368:2368
```

Open `http://127.0.0.1:2368`; redirecting to the canonical domain is expected. A working backend with a failing public hostname moves diagnosis to Traefik, tunnel, DNS, or TLS.

## Images fail, login loops, or publishing fails

```sh
kubectl -n ghost get pvc ghost data-ghost-mysql-0
kubectl -n ghost describe deployment ghost
kubectl -n ghost get events --sort-by=.lastTimestamp
```

Both claims should be Bound. Mount/read-only errors affect content; MySQL disk-full errors affect publishing and login. Check free space through [Storage](Storage-and-databases). After restoring content, permission errors require checking UID/GID 1000 ownership. An empty replacement PVC would lose the content it should recover.

## Mail or federation fails while posts work

Inspect Ghost logs around one test delivery. SMTP authentication errors point to `ghost-secret`/provider credentials; timeouts point to egress/provider availability. A healthy TCP probe does not test email.

```sh
kubectl -n ghost get secret ghost-secret ghost-mysql-secret
kubectl -n ghost logs deployment/ghost-activitypub --tail=100
kubectl -n ghost get endpointslice -l kubernetes.io/service-name=ghost-activitypub
```

For federation-only failures, check proxy logs, route matching, and social setup in Ghost's UI before restarting Ghost or MySQL. Secret presence can be checked without exposing its payload.

## Recovery and backups

Recover a consistent MySQL backup and matching content directory, then the credential Secrets before starting Ghost. Preserve the canonical URL and verify images, admin login, and a draft publication. Longhorn replication/snapshots do not prove both components have usable off-cluster backups. [Live storage reference](Live-storage-reference) locates current PVs and backup coverage.

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/ghost.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/ghost/values.yaml).
- [Supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/ghost).
