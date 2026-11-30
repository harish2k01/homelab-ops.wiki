# 🏠 Homelab handbook

This handbook explains how the homelab is built, how its services work together,
and how to diagnose and recover them. Start with the architecture to learn the
system, or choose the symptom below when something is broken.

## Bookshelf

| Book | What you will learn |
|---|---|
| [Platform foundations](Platform-guide) | Cluster layout, request paths, DNS/TLS, storage, secrets, metrics, and logs |
| [Application guides](Application-guides) | How each service is configured, its dependencies and data, and its troubleshooting procedures |
| [Media stack](Media-services) | Requests, indexers, downloading, shared paths, import, subtitles, and playback |
| [Delivery and runners](CI-and-runners) | GitHub Actions, ARC workers, image releases, PR resource previews, and how merging deploys through the root Application |
| [Operations handbook](Operations-handbook) | Practical checks and interpretation, organized by failure symptom |
| [Technical reference](Technical-reference) | Exact addresses, routes, Service ports, claim/volume mappings, and dated inventories |

## Something is broken

| Symptom | Start here |
|---|---|
| Website will not load, TLS fails, or a route returns 404/502 | [Trace a request](Networking-and-access) |
| Pod stays Pending, MountVolume fails, or files disappear | [Storage diagnosis](Storage-and-databases) |
| Database connection fails or a restore is needed | [Database operation and recovery](Storage-and-databases) |
| Download completes but import/playback/subtitles fail | [Media paths and integrations](Media-services) |
| GitHub job is queued or a PR preview fails | [CI and runners](CI-and-runners) · [GitOps workflows](GitOps-workflows) |
| Dashboard has no data or logs stop arriving | [Metrics and log diagnosis](Observability) |
| Application cannot find a Secret or rejects a credential | [Secrets and identity](Secrets-and-identity) |
| One application fails while the platform works | [Choose its service guide](Application-guides) |

## How to read a service guide

Each guide starts with the service's job and the way it is deployed here. It then
explains connections and persistent state before the symptom-based checks. Read
the expected result beside each command: a successful Kubernetes deployment does
not establish that a database login, an indexer connection, or an external request
works. Recovery notes identify which state must be preserved.

The repository supplies desired configuration. Some connections live in the
application's database or web UI rather than in Helm values. Those boundaries are
spelled out where they affect debugging. Secrets reach the cluster only through
Sealed Secrets.

Infrastructure domains, IPs, NFS exports, and volume identifiers are included for
practical diagnosis. Credentials, private keys, and Secret payloads are excluded.
The [network chapter](Networking-and-access) explains the intended public
`*.harish2k01.xyz` and internal `*.k8s.harish2k01.xyz` paths, including the distinction
between DNS, routing, and Cloudflare authentication.

Configuration and live checks were reviewed on 19 October 2026 and refreshed on
1 December 2026 (Talos v1.14.7, Kubernetes v1.37.3, the root app of apps, removed
Applications, the shared media database and Talos node logs). Dated inventories
belong to [Technical reference](Technical-reference); use the guide's commands to
check the state that exists during your incident.
