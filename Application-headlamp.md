# 🧭 Headlamp

Headlamp is the browser Kubernetes interface at **https://headlamp.k8s.harish2k01.xyz**. Requests traverse Traefik's HTTPS listener → HTTPRoute `headlamp/headlamp` → Service `headlamp:80` → Deployment `headlamp`. Headlamp then talks to the cluster API using its configured in-cluster context **olympus**.

The Helm values create a cluster-admin RoleBinding, while `unsafeUseServiceAccountToken` is false. A working UI and a user's authorized API actions are separate concerns; do not enable unsafe token reuse to hide login/RBAC problems.

## When the page does not load

```sh
kubectl -n headlamp get deployment headlamp
kubectl -n headlamp get service headlamp
kubectl -n headlamp get endpointslice
kubectl -n headlamp describe httproute headlamp
kubectl -n headlamp logs deployment/headlamp --tail=100
curl -I --resolve headlamp.k8s.harish2k01.xyz:443:10.10.10.252 https://headlamp.k8s.harish2k01.xyz/
```

A ready Service endpoint with route Accepted/ResolvedRefs narrows the issue to the app or client path. A direct `.252` success and ordinary browser failure points to split DNS, certificate, or client access.

## When the UI opens but resources show Forbidden

Check the identity/session used by Headlamp and the Kubernetes authorization for that identity. Blank OIDC defaults in Helm do not constitute a working external login provider. Inspect API errors in the browser and server logs without copying bearer tokens.

For an operator with kubectl access, reproduce the denied read using that user's context; an administrator's successful query does not validate the user's permissions. Check the configured service-account binding separately before changing it.

Recover access by correcting the intended identity/binding in Git. Avoid creating a long-lived administrator token merely to regain a dashboard; kubectl remains the direct diagnostic path while the UI is repaired.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/headlamp/values.yaml), [route](https://github.com/harish2k01/homelab-ops/tree/main/manifests/headlamp).
