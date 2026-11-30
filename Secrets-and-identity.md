# 🔐 Secrets and service identities

Applications receive credentials through Kubernetes Secret references. Sealed
Secrets supplies the active Git-to-cluster delivery path: encrypted objects can
be committed, while the controller decrypts them inside the cluster. A missing
Secret, a failed decryption, and a credential rejected by its external service
are different incidents. This chapter follows those boundaries and explains
which identity authorizes GitHub, Argo CD, and application operations.

## Current secrets path

Sealed Secrets is the active Git-to-Kubernetes secrets mechanism. Its controller is deployed in `kube-system` with fullname `sealed-secrets-controller` and key Secret **prefix** `sealed-secrets-key`, verified from its `--key-prefix` argument. This is not a claim that there is exactly one Secret with that fixed name; key rotation can create multiple key resources. Encrypted SealedSecret objects accompany application resources, and the controller produces the Kubernetes Secrets consumed by pods and operators. Some charts, including Cloudflared, embed the encrypted SealedSecret declaration in values rather than a separate manifest directory.

Applications reference Secret names and key names through `secretKeyRef`, existing-secret chart options, or operator resources. Examples include `immich-db-secret`, `grafana-admin-secret`, `arc-github-app`, Cloudflare DNS credentials, and tunnel authentication. These names explain the wiring; the plaintext and encrypted payloads are omitted here. A Secret reference does not cause Kubernetes to create that Secret automatically.

The controller encryption key is essential for recovery. Reapplying encrypted objects to a new cluster with unrelated controller keys does not recover the original credentials. The repository's public manifests are therefore not a substitute for a private backup of the encryption keys and the external systems' credential recovery process. Sealing scope and namespace/name bindings also matter when moving an application.

CloudNativePG generates some application connection credentials, such as `sonarqube-database-app`; these are runtime resources owned by its database Cluster rather than a shared static credential used across databases.

## Sealing a new Secret

Seal against the live controller and commit only the encrypted output. The `kubeseal` binary must match the controller closely enough to fetch its certificate:

```sh
kubectl -n <namespace> create secret generic <name> \n  --from-literal=<key>=<value> --dry-run=client -o yaml \n  | kubeseal -o yaml > charts/<app>/sealedsecret.yaml
```

List the file in that folder's `kustomization.yaml` (or in the chart's `sealedSecret` values where the chart supports it). The controller only decrypts for the namespace and name the Secret was sealed with; renaming or moving it needs a reseal.

External Secrets Operator and HashiCorp Vault were never running; their Application files were removed on 1 December 2026 and their charts remain in the repository. Sealed Secrets is the only Secret delivery path.

## Identity boundaries

GitHub PR preview uses Argo CD's `gitops-preview` API-key account and repository
secret `ARGOCD_AUTH_TOKEN`. Its allowed operations read Application inventories,
managed resources/manifests, and cluster capabilities. Actions does not need
Application create/update/sync/delete permission. The native dry-run comparison's
Kubernetes identity is the Argo API server; see [preview RBAC diagnosis](GitOps-workflows)
when Kubernetes refuses that comparison.

The former main-push deployment workflow and its `gitops-pr-deployer` account were
removed in October 2026. Deployment needs no GitHub identity at all: Argo CD pulls
from `main`, and the root Application `argocd-apps` keeps Applications in step
with `argocd-apps/`.

The ARC runner controller uses a GitHub App Secret to register repository-scoped runners. Release/version updates also depend on GitHub App authorization in their calling workflow. Kubernetes ServiceAccounts and RBAC authorize controller/API access inside the cluster; they are different identities from a GitHub App installation.

Ingress routing and a valid TLS certificate do not provide application authorization by themselves. Grafana, Argo CD, Headlamp, Vaultwarden, and other applications retain their own login and authorization behavior. Tunnel and tailnet policy may add access restrictions, but their complete external administration state is not represented in these manifests.

## Diagnosing missing credentials

```sh
kubectl -n kube-system get deployment sealed-secrets-controller
kubectl get sealedsecrets.bitnami.com -A
kubectl -n <namespace> describe sealedsecret <name>
kubectl -n <namespace> get secret <name> -o name
kubectl -n <namespace> describe pod <pod>
```

Inspect controller events and the consuming pod's missing-Secret or missing-key error. Confirm the Secret name, namespace, and expected key without printing its value. An application-specific authentication error after successful injection points to validity or permissions in the external service, rather than merely the existence of the Secret.

Sources: [Sealed Secrets values](https://github.com/harish2k01/homelab-ops/blob/main/charts/sealed-secrets/values.yaml), [ARC integration manifests](https://github.com/harish2k01/homelab-ops/tree/main/charts/actions-runner-controller).
