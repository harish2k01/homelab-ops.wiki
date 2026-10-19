# 🚧 ingress-nginx declaration

This repository retains an **ingress-nginx** Application and values, but the Application was absent from live Argo inventory and no Kubernetes Ingress resources were present. The active HTTP path is **Traefik + Gateway API HTTPRoutes** at **10.10.10.252**.

Treat this as a retained declaration, not the first controller to restart when a current application hostname fails. Its values declare an nginx default IngressClass; enabling it changes the cluster's ingress landscape and may request another LoadBalancer address.

## When an application URL fails

```sh
kubectl get ingress -A
kubectl get httproute -A
kubectl -n traefik describe gateway traefik-gateway
kubectl -n argocd get application ingress-nginx
```

If the service is an HTTPRoute consumer, follow its Traefik route and backend. An empty Ingress list means nginx has no route objects to serve for that application. A route attached to `traefik-gateway/websecure` does not become an nginx Ingress through installation of this chart.

## Before intentionally enabling nginx

Review IngressClass ownership/defaults, service ports and LoadBalancer allocation, TLS termination, and whether any hostname should move from Traefik. The current MetalLB pool only contains **.251 and .252**, both allocated; installing another LoadBalancer must include an address plan.

```sh
kubectl get ingressclass
kubectl -n metallb-system get ipaddresspool ingress-pool
kubectl -n ingress-nginx get deployment,service
```

If deployed later, diagnose controller availability and Service allocation before testing Ingress host/path rules. Do not switch a route between controllers or consume the shared address as an incidental outage fix. Keep the working Traefik path until migration checks and a rollback route are prepared.

Sources: [retained Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/ingress-nginx.yaml), [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/ingress-nginx/values.yaml), [network architecture](Networking-and-access).
