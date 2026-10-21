# Troubleshooting

Begin with the failing boundary: source retrieval/rendering, resource reconciliation, scheduling, storage, application readiness, access routing, or observability. Those boundaries produce different errors and need different evidence. Inspect current resource status before retrying a deployment or changing a chart.

## Application cannot render

Check the Application's source repositories, chart revision, `$values` references, and access credentials. A GHCR `403` indicates repository/package access failure; a chart timeout indicates a retrieval failure. Neither is a valid “no changes” preview. Multi-source applications require the proposed Application configuration and all its values, not only an override of this repository's Git revision.

```sh
kubectl -n argocd get application <application-name>
kubectl -n argocd describe application <application-name>
```

For workflow-specific behavior and structured diff output see [GitOps workflows](GitOps-workflows). The [older workflows](Current-GitOps-workflows)
are retired history; they are not current apply/retry procedures. Check the exact revision and source versions recorded by the run before comparing its output to current cluster state.

## Sync succeeds but Application remains OutOfSync

A successful operation can coexist with persistent drift. Inspect the named remaining resources and their field differences. Common causes include immutable StatefulSet claim templates, controller-mutated fields, externally managed objects, and changes rejected during apply. Determine whether the desired field is intended and who owns it before adding an ignore rule. A broad ignore can hide a future real deployment change.

Healthy workload status means the current workload passes its health checks; it does not mean every declared field converged. Conversely, Synced resources can still have a degraded application. Keep operation outcome, sync status, and health as separate findings.

## Pod Pending or volume unavailable

```sh
kubectl -n <namespace> get pods,pvc
kubectl -n <namespace> describe pod <pod>
kubectl -n <namespace> describe pvc <claim>
kubectl -n <namespace> get events --sort-by=.lastTimestamp
```

Check scheduling constraints and resource requests, then claim binding and mount events. Cloudflared balances replicas across eligible labeled zones but does not declare a two-zone minimum. SMART exporters require a classified bare-metal node. A Bound NFS claim can still fail due to server reachability or permissions; a Longhorn claim can fail attachment or become degraded. Follow [Storage and databases](Storage-and-databases) before changing or recreating persistent resources.

## Database connection fails

For Immich and SonarQube, inspect their CloudNativePG Cluster, database pod readiness, and `-rw` Service endpoints. Confirm the consuming application references the right database name, Service, Secret name, and key. Inspect Secret existence without printing its contents. Immich also depends on its VectorChord extensions and Valkey integration. A healthy PostgreSQL process does not prove schema migration or application authentication succeeded.

## URL fails while pods are healthy

Follow DNS → LoadBalancer reachability → Gateway listener → accepted HTTPRoute → resolved backend Service → EndpointSlice → pod. For TLS, inspect the `wildcard-k8s` Certificate and `letsencrypt-cloudflare` issuer. A route attached to the wrong listener or namespace can fail independently of the backend. [Networking and access](Networking-and-access) provides the concrete object names and checks.

## Missing credentials or authentication rejected

Inspect the SealedSecret's condition and the destination Secret's existence. Confirm controller key availability after cluster recovery. If injection works but an external API rejects authentication, inspect credential scope, expiration, or permissions in that service. Vault and External Secrets Operator are staged and are not the active producer for the current Sealed Secrets path. See [Secrets and identity](Secrets-and-identity).

## Dashboard says No data

Check exporter endpoint reachability, selected ServiceMonitor/ScrapeConfig, Prometheus target status, metric names/labels, dashboard data source, and query time range. For logs, check Alloy's Kubernetes discovery and Loki write errors separately. A Grafana Git Sync/import success only establishes that the dashboard definition arrived. It does not establish that the selected data source has matching current series. See [Observability](Observability) and [Physical SSD monitoring](Physical-SSD-monitoring).

## Runner job never starts or fails fetching packages

Check the repository's `runs-on` label against its ARC scale set, listener/controller status, GitHub App registration permissions, and Pending pod events. Only the designated build sets enable DinD. Registry authentication, DNS, pod networking, and nested Docker networking should be investigated separately; the checked-in scale-set values do not set a universal MTU override. See [CI and runners](CI-and-runners).

## Media download finishes but import fails

Compare the client-reported completed path with the importing application's `/vault` view and UID/GID permissions. Confirm the shared claim is mounted read/write in automation applications. Jellyfin intentionally receives read-only subdirectory mounts and a separate configuration claim. Follow [Media services](Media-services) for the path model.

Source entry points: [Application resources](https://github.com/harish2k01/homelab-ops/tree/main/argocd-apps), [supplementary manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests), [chart configuration](https://github.com/harish2k01/homelab-ops/tree/main/charts), [workflow scripts](https://github.com/harish2k01/homelab-ops/tree/main/.github/scripts).
