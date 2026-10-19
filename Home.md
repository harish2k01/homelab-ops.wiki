# Homelab Ops

This wiki is the architecture and operations reference for the Kubernetes homelab
managed by [homelab-ops](https://github.com/harish2k01/homelab-ops). It covers the
platform, application configuration, service integrations, delivery, and diagnosis.

The application inventory follows the repository's declared setup, which the
maintainer describes as in use. **External Secrets Operator and HashiCorp Vault
are configured but not currently used.** The wiki documents their configuration
without presenting them as active dependencies of the other applications.

## Start here

| Looking for | Reference |
|---|---|
| How the platform fits together | [Architecture](Architecture) |
| One application's version, values, persistence, or integration | [Application catalog — 64 declared Applications](Application-catalog) |
| DNS, Gateway API, public routes, TLS, tunnels, or private access | [Networking and access](Networking-and-access) |
| Longhorn, NFS, shared media, or PostgreSQL | [Storage and databases](Storage-and-databases) |
| Prometheus, logs, dashboards, exporters, or alerts | [Observability](Observability) |
| Physical disk discovery and detailed SMART reports | [Physical SSD monitoring](Physical-SSD-monitoring) |
| Sealed Secrets and the staged secret-provider integration | [Secrets and identity](Secrets-and-identity) |
| ARC runner scale sets and build/release integration | [CI and runners](CI-and-runners) |
| How the media applications connect | [Media services](Media-services) |
| Existing automation and the workflow upgrade | [Documented main implementation](Current-GitOps-workflows) · [Workflow update](GitOps-workflows) |
| Adapting or rendering the configuration locally | [Getting started](Getting-started) |
| A service is unavailable or an Application is OutOfSync | [Troubleshooting](Troubleshooting) |

## Reading an Application page

Each page records its purpose, namespace, chart or Git sources, revision, release
name, synchronization behavior, selected configuration, disabled feature switches,
and supporting Kubernetes resources. Configuration tables are expandable so the
main explanation remains readable.

The linked source files contain the authoritative configuration. Values shown in
the wiki are the values supplied by the repository; a value appearing there is
not necessarily a change from the upstream chart default. An empty or absent
override is distinguished from a feature explicitly disabled with `enabled: false`.

Application state created through a web UI—such as media API connections, users,
monitor definitions, or synchronization peers—can live outside Git. Deployment
configuration describes the service and its integration points without claiming
to reproduce that private runtime state.

## Configuration and documentation status

Application pages were assembled from the repository configuration on **19 October
2026**. Declared Applications are treated as in use as described above, rather
than being represented as a separate, continuous live-health audit. Application
versions and runtime settings can advance after this documentation snapshot.

The delivery overhaul is documented separately because its prepared workflow
implementation is pending merge and activation. The existing implementation is
linked to its exact Git revision, preserving a reference while that change is
reviewed.

Credentials, private keys, Secret/SealedSecret payloads, contact identifiers, private
addresses, and identifying storage handles are omitted. Namespace names, service
names, ports, storage classes, resource budgets, and integration flows remain
documented because they explain how the system works.
