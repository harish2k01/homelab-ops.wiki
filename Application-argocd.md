# 🔄 Argo CD

Argo CD renders and reconciles sources configured on registered Applications. The application controller compares desired manifests against Kubernetes; `argocd-repo-server` fetches sources and renders charts; `argocd-server` serves the UI/API. Redis is internal supporting state. Applications are defined in `argocd-apps/`, generally with automatic prune and self-heal.

The UI is **https://argocd.k8s.harish2k01.xyz**. Traefik terminates TLS at `traefik-gateway/websecure`, then sends HTTP to `argocd/argocd-server:80`; `server.insecure: true` is deliberate for this backend hop. It does not make the browser endpoint HTTP.

```mermaid
flowchart LR
  Git[Git Application and values] --> Repo[repo-server render]
  Repo --> Controller[application controller]
  Controller --> API[Kubernetes API]
  API --> Controller
  Browser[Browser] --> Traefik[Traefik HTTPS]
  Traefik --> Server[Argo server HTTP]
```

## When a change does not reach the cluster

```sh
argocd app get argocd
kubectl -n argocd get applications
kubectl -n argocd get statefulset argocd-application-controller
kubectl -n argocd get deployment argocd-repo-server argocd-server
kubectl -n argocd logs statefulset/argocd-application-controller --tail=100
kubectl -n argocd logs deployment/argocd-repo-server --tail=100
```

For the affected Application, inspect its Conditions and operation result before syncing again. ComparisonError usually concerns chart/Git fetch or rendering. OutOfSync with a healthy workload concerns convergence; Degraded concerns the underlying resource. A missing Application is different from an existing Application with failed workloads.

## When the UI works but CI is forbidden

Preview uses the read-only `gitops-preview` account through repository secret
`ARGOCD_AUTH_TOKEN`. Confirm that account and its Application/cluster-read policy.
GitHub Actions does not apply or sync Applications, and no deployment token is
required for preview. Do not substitute an administrator token to bypass a denial.

```sh
kubectl -n argocd get configmap argocd-rbac-cm -o yaml
kubectl -n argocd get configmap argocd-cmd-params-cm -o yaml
kubectl -n argocd describe httproute argocd-server
```

The root Application `argocd-apps` syncs every file in `argocd-apps/`: a new file
registers an Application, a changed file updates it, and a removed file deletes it
along with everything it manages (each child carries
`resources-finalizer.argocd.argoproj.io`). Only `bootstrap/argocd-apps.yaml` is
applied by hand. See [GitOps workflows](GitOps-workflows). For UI network failures follow [Networking](Networking-and-access). Recovery should fix source/configuration first; self-heal can reverse manual resource edits.

## When a preview reports blocked resources or an API failure

The API server dry-runs **existing** resources using its Kubernetes identity.
A deterministic immutable-field, schema, or admission rejection is isolated with
a bounded number of serial requests; other verified resource changes stay visible.
Blocked resources are excluded from change counts and keep the check failed.
Read the named resource and the separately labeled rendered intent before choosing
any data or workload migration. A rendered addition is not admission-checked.

Transport, authentication, RBAC, and invalid protocol responses are global
failures, not reasons to retry every object individually. Check `argocd-server`
readiness, previous termination reason, and logs around the failed request. A
StatefulSet immutable claim-template error calls for migration planning, while
`OOMKilled` calls for inspecting API memory; these need different remedies.
The [preview runbook](GitOps-workflows) preserves the exact RBAC and memory checks.
Changing an Application's destination/project/comparison policy cannot be safely
predicted using its old live policy and is reported explicitly.

Actions makes no persistent cluster writes and performs no replacement, PVC
expansion, registration, sync, or data migration. Argo CD's own configured auto-sync
continues independently, so inspect current state before any recovery operation.

Sources: [values and account policy](https://github.com/harish2k01/homelab-ops/blob/main/charts/argocd/values.yaml), [routes](https://github.com/harish2k01/homelab-ops/tree/main/charts/argocd).
