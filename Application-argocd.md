# 🔄 Argo CD

Argo CD converts repository Application definitions into deployed resources. The application controller compares desired manifests against Kubernetes; `argocd-repo-server` fetches sources and renders charts; `argocd-server` serves the UI/API. Redis is internal supporting state. Applications are defined in `argocd-apps/`, generally with automatic prune and self-heal.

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

Preview uses `gitops-preview`; reconciliation uses `gitops-pr-deployer`. Confirm account/RBAC configuration and which GitHub secret/environment the run receives. Do not substitute an administrator token just to bypass a denied action.

```sh
kubectl -n argocd get configmap argocd-rbac-cm -o yaml
kubectl -n argocd get configmap argocd-cmd-params-cm -o yaml
kubectl -n argocd describe httproute argocd-server
```

An Actions job waiting for a GitHub environment approval has not reached the Argo API. Diagnose that in [GitOps workflows](GitOps-workflows), not by changing cluster RBAC. For UI network failures follow [Networking](Networking-and-access). Recovery should fix source/configuration first; self-heal can reverse manual resource edits.

Sources: [values and account policy](https://github.com/harish2k01/homelab-ops/blob/main/charts/argocd/values.yaml), [routes](https://github.com/harish2k01/homelab-ops/tree/main/manifests/argocd).
