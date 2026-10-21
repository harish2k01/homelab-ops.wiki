# 🏗️ Homelab architecture

The homelab uses Kubernetes as the application platform, Argo CD to reconcile
configuration, Longhorn for application block storage, and a separate NFS server
for shared files. Network access, secret delivery, databases, and monitoring are
independent services. Understanding their boundaries makes failures easier to
locate: a broken ingress route needs a different recovery from an unavailable
NFS export.

## Machines and infrastructure

| Machine | Address | Role |
|---|---|---|
| `zeus` | `10.10.10.220` | Kubernetes control plane |
| `hermes` | `10.10.10.221` | Worker and Longhorn storage node |
| `apollo` | `10.10.10.222` | Worker and Longhorn storage node |
| `athena` | `10.10.10.223` | Worker and Longhorn storage node |
| NFS server | `10.10.10.104` | Shared media, Warehouse, and Immich library exports |
| Separate public origin | `10.10.10.200:443` | Origin used by the apex/`*.harish2k01.xyz` tunnel rules; its proxy configuration is outside the Kubernetes audit |

The four Kubernetes nodes run Talos. MetalLB allocates LAN Service addresses from
`10.10.10.251–10.10.10.252`; those addresses are not node addresses. AdGuard DNS
uses `.251`. Traefik HTTP/HTTPS and Syncthing's separate ports share `.252`.
See [Live network reference](Live-network-reference) for the port-level map.

## How a request reaches an application

The internal service zone is `*.k8s.harish2k01.xyz`. A LAN request for one of these
hosts reaches Traefik at `.252`, selects the HTTPS listener and HTTPRoute, then
the backend Service and ready pod. Public tunnel rules have distinct origins:
the apex/`*.harish2k01.xyz` rules target `.200`, while the `.in` website and Umami
rules target `.252`. Do not assume the public proxy is the Kubernetes gateway.

```mermaid
flowchart TD
    LAN[LAN / private client] --> DNS[Internal DNS]
    DNS --> GW[Traefik 10.10.10.252]
    Internet[Public client] --> CF[Cloudflare edge and access policy]
    CF --> T[cloudflared connectors]
    T -->|apex and wildcard xyz| P[Separate origin 10.10.10.200]
    T -->|harish2k01.in and Umami| GW
    GW --> R[HTTPRoute]
    R --> S[Kubernetes Service]
    S --> A[Ready application pod]
```

The diagram shows observed origin selection, not an audit of `.200`'s downstream
proxy configuration. The maintainer's policy keeps the k8s zone non-public and
uses Cloudflare authentication for intended public access. DNS visibility,
Cloudflare edge policy, connector token validation, and application login are
separate layers; their verified details are in [Networking and access](Networking-and-access).

## How configuration becomes a workload

An Argo Application combines a chart with this repository's values and, where
needed, additional manifests. A values-only Git source supplies Helm inputs; it
does not deploy files by itself. Operator controllers then create resources from
the declared APIs: CloudNativePG creates database instances, cert-manager issues
certificates, and Sealed Secrets creates the Secrets consumed by applications.

```mermaid
flowchart TD
    G[Git: Application definitions, values, manifests] --> Argo[Argo CD]
    C[Helm / OCI chart source] --> Argo
    Argo --> K[Kubernetes API]
    K --> W[Deployments / StatefulSets / Services]
    K --> CR[Operator custom resources]
    CR --> OP[CNPG / cert-manager / other controllers]
    OP --> Runtime[Database pods, TLS Secrets and managed resources]
```

GitHub Actions renders proposed configuration and publishes resource differences
for review. It does not write to the cluster. Existing Applications follow their
sources through Argo CD's independent automated-sync settings. Application YAML
must itself be managed by a parent/ApplicationSet or registered by an operator:
adding or deleting a Git file alone does not create or delete the live Application.
See [PR previews and Argo CD delivery](GitOps-workflows) for those lifecycle boundaries.

## Where application data lives

Longhorn provisions application configuration and database volumes. Static NFS
claims expose shared datasets from `.104`: media uses `/mnt/MasterPool/Vault`,
Syncthing and Immich external libraries use `/mnt/Personal/Warehouse`, and Immich's
managed library uses its `ImmichMetaData` subdirectory. Shared photos/media and
database metadata have separate recovery requirements.

```mermaid
flowchart LR
    App[Application pod] -->|configuration / database PVC| LH[Longhorn block volume]
    LH --> Replicas[Replicas on worker storage disks]
    Media[Media automation and library pods] -->|media-vault-pvc| NFS[NFS 10.10.10.104]
    Immich[Immich] -->|library claims| NFS
    Immich --> DB[CNPG PostgreSQL]
    DB --> LH
    Syncthing[Syncthing] -->|Warehouse claim| NFS
```

Replication is not backup history. Longhorn's default backup URL is unset, and
the three live CNPG clusters have no configured CNPG backup schedule. RailWatch
has a separate logical dump job that writes inside the cluster. Read
[Storage and databases](Storage-and-databases) before planning a restore.

## How to observe the platform

Prometheus collects metrics through discovery resources and exporters. Grafana
queries Prometheus and Loki; Alloy supplies pod logs to Loki. Metrics can work
while logs fail, and an exporter can be healthy while a Grafana query uses the
wrong labels. [Observability](Observability) traces these pipelines and their
failure checks. [Secrets and identity](Secrets-and-identity) explains the active
Sealed Secrets path; Vault and External Secrets are configured but unused.

Next: [Networking and access](Networking-and-access), then
[Storage and databases](Storage-and-databases). The [source repository](https://github.com/harish2k01/homelab-ops)
contains the owning configuration; [Application guides](Application-guides)
explains the services individually.
