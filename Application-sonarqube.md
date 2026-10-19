# 🔎 SonarQube code analysis

SonarQube Community runs at **https://sonarqube.k8s.harish2k01.xyz** in namespace `sonarqube`. CI scanners submit analysis, the compute engine processes it, and PostgreSQL stores results. A successful scanner upload does not mean its quality gate has finished.

## Server and database layout

HTTPRoute `sonarqube-sonarqube-http-route` → Service `sonarqube-sonarqube:9000` → StatefulSet `sonarqube-sonarqube`. JDBC points to `sonarqube-database-rw:5432/sonarqube`, managed by CloudNativePG Cluster `sonarqube-database`. Credentials come from `sonarqube-database-app`; this is not the chart's bundled database.

Server PVC `sonarqube-sonarqube` is 2Gi Longhorn; CNPG uses `sonarqube-database-1` (2Gi). The database has one instance, with no replica failover capacity. The server requests 2Gi memory with a 4Gi limit. Filesystem/sysctl initialization is enabled, so init-container failure can block startup before ordinary application logging. MCP and the optional Prometheus exporter/PodMonitor are disabled in the supplied values.

## Server will not become ready

```sh
kubectl -n sonarqube get statefulset sonarqube-sonarqube
kubectl -n sonarqube describe pod sonarqube-sonarqube-0
kubectl -n sonarqube logs sonarqube-sonarqube-0 --all-containers --tail=120
kubectl -n sonarqube get cluster sonarqube-database
kubectl -n sonarqube logs sonarqube-database-1 -c postgres --tail=100
```

Check init-container status first. Permission/sysctl errors call for initialization/node prerequisites; JDBC errors call for the CNPG primary and Secret reference. `OOMKilled` calls for memory/JVM workload review. Search/Elasticsearch failures appear separately from PostgreSQL errors.

```sh
kubectl -n sonarqube get pvc sonarqube-sonarqube sonarqube-database-1
kubectl -n sonarqube get endpointslice -l kubernetes.io/service-name=sonarqube-database-rw
```

Both claims should be Bound and the primary endpoint ready. If the database is recovering, establish its recovery result before repeatedly restarting SonarQube.

## Scans upload but the quality gate stalls

Open Background Tasks for the affected project and match the CI task ID. Queued tasks point to compute capacity; failed tasks have a server-side error; completed tasks without a reported gate point to CI polling/webhooks/integration setup. Tokens, project bindings, and webhooks are application state, not established by chart installation.

```sh
kubectl -n sonarqube logs statefulset/sonarqube-sonarqube --tail=200
kubectl -n sonarqube port-forward service/sonarqube-sonarqube 9000:9000
```

Open `http://127.0.0.1:9000` to separate the server from Traefik/Cloudflare. If direct access works, inspect the HTTPRoute conditions before changing scanner credentials.

## Upgrade and restore

Take a database-consistent backup before an upgrade that may migrate schema. Restore PostgreSQL and a compatible server version together, preserve credentials/settings, and allow search indexes to rebuild as needed. The server PVC does not contain the project database. Check [Live storage reference](Live-storage-reference): a Bound claim/CNPG definition does not prove a tested backup schedule.

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/sonarqube.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/sonarqube/values.yaml).
- [Supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/sonarqube).
