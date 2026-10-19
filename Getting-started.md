# Getting started

## Explore the running design

Start with [Architecture](Architecture) for the platform and data paths, then the [Application catalog](Application-catalog) for individual deployments. This wiki describes the checked-in setup as in use, except the staged External Secrets Operator and Vault integrations. It does not require a live cluster inspection to explain the declared setup, and it does not claim that runtime counters, health, or externally configured policies are fixed forever.

The most useful directory mapping is:

| Directory | What it contains |
| --- | --- |
| `argocd-apps/` | Application identity, sources, chart versions, destination, sync settings |
| `charts/<app>/values.yaml` | Helm configuration and local overrides |
| `charts/<app>/templates/` | Templates for charts maintained in this repository |
| `manifests/<app>/` | Routes, credentials wiring, database resources, static storage, monitoring |
| `infra/` | Shared Kustomize-managed infrastructure |
| `.github/workflows/` and `.github/scripts/` | Review, reconciliation, and image-version automation |

For an application, read its Application definition before its values. That identifies the upstream chart version and tells you whether the values are supplied via `$values`, a local chart, or another source. Then inspect supplementary manifests and the integration pages linked from its wiki page. Values files often include upstream defaults and commented examples; a commented setting is not an active override.

## Reproducing the pattern elsewhere

The repository is an example of an operating environment, not a one-command installer for a new network. A fresh deployment needs an existing Kubernetes cluster, Argo CD access, storage prerequisites, DNS/network reachability, and privately supplied credentials. Replace network-specific endpoints and volume bindings with your own values. Existing encrypted SealedSecrets cannot be decrypted with an unrelated installation's controller key.

Install CRDs and controllers before the custom resources that depend on them. The main relationships are Gateway API → Traefik Gateway/HTTPRoutes, cert-manager → issuer/certificate resources, Sealed Secrets → application Secrets, storage controllers → PVC consumers, CloudNativePG → database Clusters, and Prometheus Operator → monitoring CRs. Start with the platform foundations needed by the applications you intend to run, rather than applying all Applications simultaneously.

The repository does not supply the full Talos/host provisioning configuration, NAS data, external DNS zone, tunnel control-plane state, GitHub App private keys, or application database contents. Those have their own lifecycle. For storage details see [Storage and databases](Storage-and-databases); for active and staged credential paths see [Secrets and identity](Secrets-and-identity).

## Following a change through deployment

An Application can change through its chart revision, local values/templates, supplementary manifests, or a shared dependency. Changing an image reference is another desired-state update. Rendering determines the resources; Argo CD reconciles them; Kubernetes and operator controllers make the workloads ready. A green GitHub check or Synced state should be read alongside resource and application health.

[Current GitOps workflows](Current-GitOps-workflows) documents the default-branch workflow behavior. [GitOps workflows](GitOps-workflows) documents the replacement shared planner, structured differences, and reconciliation path. Keep that distinction when evaluating a PR whose workflow changes are not yet merged.

## Read-only orientation

```sh
kubectl -n argocd get applications.argoproj.io
kubectl get nodes
kubectl get pods -A
kubectl get pvc -A
kubectl get gateway,httproute -A
```

These commands give an inventory, not a complete health diagnosis. Continue with [Troubleshooting](Troubleshooting) when an Application is OutOfSync, a pod is Pending, a route fails, or telemetry is absent. Keep detailed command outputs local when they contain private addresses or application identifiers.

Sources: [repository layout](https://github.com/harish2k01/homelab-ops), [Application definitions](https://github.com/harish2k01/homelab-ops/tree/main/argocd-apps), [shared infrastructure](https://github.com/harish2k01/homelab-ops/tree/main/infra).
