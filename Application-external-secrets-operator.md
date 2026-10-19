# 🔑 External Secrets Operator

**Configured, currently unused.** The maintainer does not use ESO as the active application-secret delivery path. Its Application declaration targets namespace `external-secrets-operator`, but it was absent from live Argo inventory. Existing workloads primarily rely on Kubernetes Secrets and Sealed Secrets.

The planned integration is ESO → ClusterSecretStore → Vault → generated Kubernetes Secret. The repository contains **manifests/external-secrets-operator/vault-clustersecretstore.yaml**. That describes connectivity/authentication intent; it does not establish that a working Vault, populated secret paths, or consuming ExternalSecrets exist.

## When an application Secret is missing

Start with the workload's actual Secret reference and ownership. Do not install ESO to repair an unrelated SealedSecret.

```sh
kubectl get externalsecrets.external-secrets.io -A
kubectl get clustersecretstores.external-secrets.io
kubectl get sealedsecrets.bitnami.com -A
kubectl -n argocd get application external-secrets-operator
```

If the API kind is unknown, the corresponding CRD is absent. If ESO resources exist, inspect their Ready conditions and events before looking for controller pods. A Secret owned by Sealed Secrets belongs to [that controller](Application-sealed-secrets).

## When activating the Vault integration later

Confirm the provider URL, auth method/role, namespace/service-account access, source paths, target Secret ownership, and refresh policy. Check the planned store manifest against the actual Vault configuration; do not assume the historical values constitute a complete bootstrap.

Once intentionally deployed, inspect controller logs and store conditions to distinguish provider authentication failures from nonexistent remote paths. Avoid two controllers writing the same Secret. A migration needs a rollback path preserving the currently working consumer Secret.

No token, Vault payload, or service-account credential should be included in diagnostic output shared publicly.

Sources: [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/external-secrets-operator.yaml), [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/external-secrets-operator/values.yaml), [planned store](https://github.com/harish2k01/homelab-ops/blob/main/manifests/external-secrets-operator/vault-clustersecretstore.yaml).
