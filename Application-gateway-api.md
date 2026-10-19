# 🚦 Gateway API resources

This Application installs the standard Gateway API CRDs from **charts/gateway-api/standard-install.yaml**. It is a directory of manifests, despite the `charts/` path; there is no Helm release or Gateway API server pod to restart.

The definitions let Kubernetes accept GatewayClass, Gateway, and HTTPRoute resources. **Traefik** is the controller that implements traffic handling. Its `traefik/traefik-gateway` advertises **10.10.10.252**, with `web` on 80 and `websecure` on 443. Applications attach HTTPRoutes to that Gateway.

## When Argo reports an unknown Gateway or HTTPRoute kind

```sh
kubectl get crd gateways.gateway.networking.k8s.io httproutes.gateway.networking.k8s.io gatewayclasses.gateway.networking.k8s.io
kubectl -n argocd describe application gateway-api
kubectl api-resources --api-group=gateway.networking.k8s.io
```

Missing CRDs or an unserved apiVersion prevent resource admission; they are not a DNS issue. The Application has sync wave **-1** and server-side apply. Pruning is disabled, and conversion/status differences are ignored. Check the installed CRD versions against the actual manifests before upgrading the bundle.

## When the route exists but requests fail

```sh
kubectl get gatewayclass traefik
kubectl -n traefik describe gateway traefik-gateway
kubectl get httproute -A
```

Gateway Accepted/Programmed and HTTPRoute Accepted/ResolvedRefs should be true. An unresolved backend calls for checking its Service/port. An unattached route calls for checking parentRefs, listener sectionName, and hostname intersection. Once those are correct, inspect EndpointSlices and Traefik.

Do not delete/reinstall these CRDs as a traffic repair: deleting a CRD can remove the corresponding custom resources cluster-wide. Repair version compatibility or the controller configuration in Git.

Sources: [Application and sync policy](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/gateway-api.yaml), [CRD bundle](https://github.com/harish2k01/homelab-ops/blob/main/charts/gateway-api/standard-install.yaml), [Networking](Networking-and-access).
