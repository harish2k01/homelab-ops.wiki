# 🔏 Sealed Secrets

Sealed Secrets is the active Git-friendly path for many application credentials. Encrypted SealedSecret manifests are committed; **kube-system/sealed-secrets-controller** decrypts them into Kubernetes Secrets in the intended namespace. Applications consume the generated Secret by name.

The controller's private sealing keys are recovery-critical. Encrypted manifests alone cannot recover credentials after losing those keys. Conversely, copying Secret payloads into documentation defeats the purpose of sealing.

```mermaid
flowchart LR
  Git[Encrypted SealedSecret in Git] --> Argo[Argo CD]
  Argo --> Sealed[SealedSecret resource]
  Key[Controller private key] --> Controller[sealed-secrets-controller]
  Sealed --> Controller
  Controller --> Secret[Kubernetes Secret]
  Secret --> Workload[Application]
```

## When a pod says a Secret does not exist

```sh
kubectl -n kube-system get deployment sealed-secrets-controller
kubectl get sealedsecrets.bitnami.com -A
kubectl -n kube-system logs deployment/sealed-secrets-controller --tail=100
```

Find the SealedSecret matching the pod's expected namespace/name and inspect its conditions with `kubectl describe sealedsecret NAME -n NAMESPACE`. Check the generated Secret's metadata/type without reading its data. A missing SealedSecret is a source/deployment problem; a present one with decryption errors is a sealing/key/scope problem.

## When a previously working sealed manifest fails after migration

Confirm the ciphertext was sealed for the intended name/namespace and current controller key. Namespace/name-bound ciphertext cannot simply be renamed. After controller recovery, verify the old private keys were restored before assuming the source data is corrupt.

```sh
kubectl -n kube-system get service sealed-secrets-controller
kubectl -n kube-system get events --sort-by=.lastTimestamp
```

For intentional resealing, obtain the controller's public certificate through the established kubeseal process and use the original secret source. Do not delete a working generated Secret while testing a replacement. Avoid two systems, such as ESO and Sealed Secrets, owning the same Secret.

Before replacing/reinstalling this controller, confirm an encrypted, access-controlled backup of the sealing keys and a restore procedure. No private key or decoded Secret belongs in the wiki.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/sealed-secrets/values.yaml), [secret architecture](Secrets-and-identity).
