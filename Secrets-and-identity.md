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

## Staged integrations

**External Secrets Operator and HashiCorp Vault are configured but are not currently used.** They must not be treated as the active backend for the Secret references above.

The staged `ClusterSecretStore` named `vault` points at `http://vault.hashicorp-vault.svc:8200`, selects the KV v2 `secret` path, and describes Kubernetes authentication through mount `kubernetes`, role `external-secrets`, and ServiceAccount `external-secrets` in `external-secrets-operator`. Vault's checked-in server configuration does not enable HA or development mode. These declarations describe intended plumbing, not proof of a usable Vault auth role, initialized/unsealed server, populated secret paths, or active ExternalSecret consumers.

Adopting this path later requires both the operator resources and Vault-side policy, authentication, storage, and recovery configuration. Preserve the existing active Secret producer until consumers have a working replacement; two controllers writing the same Secret would create ambiguous ownership.

## Identity boundaries

GitHub PR preview uses Argo CD's `gitops-preview` API-key account and repository
secret `ARGOCD_AUTH_TOKEN`. Its allowed operations read Application inventories,
managed resources/manifests, and cluster capabilities. Actions does not need
Application create/update/sync/delete permission. The native dry-run comparison's
Kubernetes identity is the Argo API server; see [preview RBAC diagnosis](GitOps-workflows)
when Kubernetes refuses that comparison.

The former main-push deployment workflow was disabled on 21 October 2026 and is
being removed, together with its declared `gitops-pr-deployer` account/policy.
Existing unused GitHub secrets are not consumed by preview; their presence is
not a deployment path. The preview does not use a protected deployment environment
or ask for approval. Existing Argo CD Applications retain their independent
source tracking and automated-sync behavior.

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

Sources: [Sealed Secrets values](https://github.com/harish2k01/homelab-ops/blob/main/charts/sealed-secrets/values.yaml), [staged Vault store](https://github.com/harish2k01/homelab-ops/blob/main/manifests/external-secrets-operator/vault-clustersecretstore.yaml), [Vault values](https://github.com/harish2k01/homelab-ops/blob/main/charts/hashicorp-vault/values.yaml), [External Secrets values](https://github.com/harish2k01/homelab-ops/blob/main/charts/external-secrets-operator/values.yaml), [ARC integration manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/actions-runner-controller).
