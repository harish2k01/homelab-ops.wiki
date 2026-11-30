# Getting started with the handbook and repository

## Explore the running design

Start with [Platform foundations](Platform-guide) to read the architecture,
networking, storage, and identity chapters in order. Then choose a service from
[Application guides](Application-guides). For a current failure, start with
[Operations handbook](Operations-handbook) and use the technical references when
you need an exact address or resource mapping. The service guides combine the
repository's design with live checks.

The most useful directory mapping is:

| Directory | What it contains |
| --- | --- |
| `bootstrap/argocd-apps.yaml` | The root Application that syncs `argocd-apps/`; applied once by hand |
| `argocd-apps/` | Application identity, sources, chart versions, destination, sync settings |
| `charts/<app>/values.yaml` | Helm configuration and local overrides |
| `charts/<app>/*.yaml` and `kustomization.yaml` | Supporting resources: routes, SealedSecrets, database clusters, static storage, monitoring |
| `charts/<app>/templates/` | Templates for charts maintained in this repository |
| `charts/media/` | Shared media library volume and the media PostgreSQL cluster |
| `.github/workflows/` and `.github/scripts/` | PR preview, validation, and image-version automation |

For an application, read its Application definition before its values. That identifies the upstream chart version and tells you whether the values are supplied via `$values`, a local chart, or another source. Then inspect supplementary manifests and the integration pages linked from its wiki page. Values files often include upstream defaults and commented examples; a commented setting is not an active override.

## Reproducing the pattern elsewhere

The repository is an example of an operating environment, not a one-command installer for a new network. A fresh deployment needs an existing Kubernetes cluster, Argo CD access, storage prerequisites, DNS/network reachability, and privately supplied credentials. Replace network-specific endpoints and volume bindings with your own values. Existing encrypted SealedSecrets cannot be decrypted with an unrelated installation's controller key.

Install CRDs and controllers before the custom resources that depend on them. The main relationships are Gateway API → Traefik Gateway/HTTPRoutes, cert-manager → issuer/certificate resources, Sealed Secrets → application Secrets, storage controllers → PVC consumers, CloudNativePG → database Clusters, and Prometheus Operator → monitoring CRs. Start with the platform foundations needed by the applications you intend to run, rather than applying all Applications simultaneously.

The repository does not supply the full Talos/host provisioning configuration, NAS data, external DNS zone, tunnel control-plane state, GitHub App private keys, or application database contents. Those have their own lifecycle. For storage details see [Storage and databases](Storage-and-databases); for active and staged credential paths see [Secrets and identity](Secrets-and-identity).

## Following a change through deployment

An Application can change through its chart revision, local values/templates, supplementary manifests, or a shared dependency. Changing an image reference is another desired-state update. Rendering determines the resources; Argo CD reconciles them; Kubernetes and operator controllers make the workloads ready. A green GitHub check or Synced state should be read alongside resource and application health.

[GitOps workflows](GitOps-workflows) explains preview-only GitHub checks and Argo
CD's independent delivery path. Merging is the deploy: the root
Application registers new files, updates changed ones, and deletes the Application
(and its resources) when a file is removed. The
[older pipeline](Current-GitOps-workflows) is retained only as retired history.

## Read-only orientation

```sh
kubectl -n argocd get applications.argoproj.io
kubectl get nodes
kubectl get pods -A
kubectl get pvc -A
kubectl get gateway,httproute -A
```

Use these commands to locate the owning namespace and resource, then follow the
service guide's more specific checks. Domains, IPs, and infrastructure identifiers
are documented in the reference tables; keep credential values, authenticated
URLs, private keys, and Secret payloads out of shared diagnostic output.

Sources: [repository layout](https://github.com/harish2k01/homelab-ops), [Application definitions](https://github.com/harish2k01/homelab-ops/tree/main/argocd-apps), [charts and supporting resources](https://github.com/harish2k01/homelab-ops/tree/main/charts), [root Application](https://github.com/harish2k01/homelab-ops/blob/main/bootstrap/argocd-apps.yaml).
