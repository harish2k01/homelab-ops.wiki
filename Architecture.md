# Architecture

This homelab runs Kubernetes platform services, personal applications, media automation, observability, and repository-scoped GitHub Actions runners. The checked-in application setup is in use; External Secrets Operator and HashiCorp Vault are the exceptions: their configuration is staged, but they are not currently used for secrets delivery.

## Configuration and reconciliation

`argocd-apps/` contains the Argo CD Application definitions. Most Applications combine an upstream Helm or OCI chart with values from this repository through a `$values` source. Some also include `manifests/<app>` as a third source. A values-only source supplies files to Helm; it does not independently deploy those files. Local charts, such as the portfolio deployments, Grafana dashboard ConfigMaps, and physical SMART exporter, are rendered directly from `charts/`.

`manifests/` holds resources that sit beside a chart: HTTPRoutes, certificates, database Cluster resources, persistent volumes, monitoring configuration, and encrypted secret objects. `infra/` is a separate Kustomize Application for shared infrastructure, including the media volume claim. These resources are part of the application dependency graph even when their files are in different directories.

Argo CD runs in `argocd`, uses the in-cluster Kubernetes API destination, and delegates application operation to Kubernetes controllers. The repository describes desired resources; operator controllers subsequently create additional resources. For example, a CloudNativePG `Cluster` creates database instances and services, while a Certificate causes cert-manager to obtain and renew a TLS Secret.

Read [Current GitOps workflows](Current-GitOps-workflows) for the existing delivery implementation and [GitOps workflows](GitOps-workflows) for the replacement shared-plan implementation. The replacement must be merged before its workflow behavior becomes active.

## Request and data paths

Browser requests reach a load-balanced ingress endpoint, then Traefik's Gateway listeners, an application's HTTPRoute, its Service, and finally its pods. HTTPS terminates using the wildcard certificate in the Traefik namespace. Cloudflared provides a separate outward-connected access path, while Tailscale provides private connectivity. The mere existence of these components does not expose every Service through all three paths. See [Networking and access](Networking-and-access).

Persistent application state generally uses Longhorn. Shared media and photo libraries use explicitly bound NFS volumes; these are different from dynamically provisioned Longhorn volumes. CloudNativePG manages dedicated Immich and SonarQube PostgreSQL clusters. Applications with their own chart-managed databases keep their own database integration. See [Storage and databases](Storage-and-databases).

Metrics travel from exporters and application endpoints through Prometheus discovery objects into Prometheus, then Grafana and alert rules. Logs follow a different path: Alloy discovers pod logs and sends them to Loki. Grafana dashboards come both from chart-provisioned ConfigMaps and from the separate dashboard repository used by Grafana Git Sync. See [Observability](Observability).

## Dependencies and failure boundaries

Gateway API CRDs precede Gateway resources; cert-manager precedes Certificate resources; monitoring CRDs precede ServiceMonitors and PrometheusRules; CloudNativePG precedes its database Clusters. Sealed Secrets precedes consumption of the decrypted Kubernetes Secrets. Longhorn and NFS access must work before dependent workloads can mount storage. Git declaration does not remove these runtime dependencies.

The repository is not a complete backup of the homelab. Application databases, uploaded content, controller encryption keys, external DNS and tunnel configuration, GitHub environment settings, and application UI configuration have their own state. Entries absent from a values file may inherit upstream chart defaults; absence alone is not evidence that a feature is disabled.

## Source map

- [Application definitions](https://github.com/harish2k01/homelab-ops/tree/main/argocd-apps)
- [Chart values and local templates](https://github.com/harish2k01/homelab-ops/tree/main/charts)
- [Supplementary application resources](https://github.com/harish2k01/homelab-ops/tree/main/manifests)
- [Shared infrastructure Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/infra.yaml)
- [Application catalog](Application-catalog)
