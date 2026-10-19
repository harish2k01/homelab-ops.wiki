# 🔐 HashiCorp Vault

**Configured, currently unused.** Vault is not the active secret backend for this homelab. Its maintained Application targets `hashicorp-vault`; the Application was absent from live Argo inventory. Do not treat Vault availability as a prerequisite for an existing application's Secret unless that workload actually consumes it.

The repository keeps Vault Helm values and an HTTPRoute for a possible future installation. The values disable the injector and disable Vault's internal TLS. That needs deliberate review alongside the intended network path before activation; it is not proof of a complete production secret service.

## When an application reports a missing credential

Trace the pod's Secret reference first. Sealed Secrets and manually supplied Kubernetes Secrets are separate from Vault.

```sh
kubectl -n argocd get application hashicorp-vault
kubectl -n hashicorp-vault get pods,services,pvc
kubectl get clustersecretstores.external-secrets.io
```

An absent namespace/Application is expected for an unused integration. It does not explain a missing Secret whose owner is the Sealed Secrets controller. See [Secrets and identity](Secrets-and-identity).

## Before enabling Vault

Document initialization, unseal or auto-unseal, operator custody of recovery keys, persistent storage, a tested backup/restore process, and the precise ESO authentication policy. Installation alone does not configure auth roles, policies, KV mounts, or secret data.

If Vault is deliberately running later, use `vault status` against the intended endpoint and inspect pod readiness. An initialized-but-sealed server needs the established unseal procedure; an uninitialized response is not an instruction to initialize over a supposedly restored volume. Confirm storage identity and recovery plan first.

Never publish root tokens, unseal/recovery keys, or KV values in wiki diagnostics. Back up Vault state through an intentional process before changing storage or Helm topology; Longhorn replication is not Vault recovery documentation.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/hashicorp-vault/values.yaml), [supporting route](https://github.com/harish2k01/homelab-ops/tree/main/manifests/hashicorp-vault), [unused ESO integration](Application-external-secrets-operator).
