# 🏗️ Platform foundations

Read this book in order when learning the homelab. Each chapter follows a boundary
that can fail independently: a reachable node does not guarantee a mounted volume,
and a running pod does not guarantee that a hostname reaches it.

1. [Architecture](Architecture) — nodes, controllers, external dependencies, and the end-to-end diagrams.
2. [Networking and access](Networking-and-access) — DNS, public tunnel origins, LAN access, MetalLB, Traefik, HTTPRoutes, and TLS.
3. [Storage and databases](Storage-and-databases) — Longhorn versus NFS, application configuration versus shared files, PostgreSQL, and backup/recovery boundaries.
4. [Secrets and identity](Secrets-and-identity) — how encrypted Git resources become Kubernetes Secrets and which identity authorizes each operation.
5. [Observability](Observability) — metric discovery, dashboards, alerts, log collection, and how to check the monitoring pipeline itself.
6. [Physical SSD monitoring](Physical-SSD-monitoring) — hardware classification, exporter placement, SMART reports, and disk-level diagnosis.
7. [CI and runners](CI-and-runners) — repository-specific workers and the path from a published image to reconciled configuration.

After these chapters, use [Application guides](Application-guides) for the
service-specific configuration. During an incident, [Operations handbook](Operations-handbook)
provides a shorter path to the failing boundary. Exact current mappings are kept
in [Technical reference](Technical-reference), rather than repeated as health
snapshots in every chapter.
