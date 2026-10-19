# 🌐 Traefik gateway

Traefik is the HTTP routing and TLS termination point at `10.10.10.252`. MetalLB
advertises that LAN address for Service `traefik/traefik`. The Gateway API objects
then select the listener, hostname/path, and application backend. No Kubernetes
Ingress objects were present in the audited cluster, so start with HTTPRoutes
rather than looking for an NGINX Ingress rule.

## How a request is selected

`traefik-gateway` uses GatewayClass `traefik`. Listener `web` accepts HTTP on80;
`websecure` accepts HTTPS on443 and uses `wildcard-k8s`. Routes can attach from
other namespaces. Most application HTTPRoutes explicitly select `websecure`.
SonarQube's route omits `sectionName` and attaches to both listeners; an accepted
HTTP listener does not automatically imply HTTP-to-HTTPS redirection.

```mermaid
flowchart LR
    Host[Host / SNI and URL path] --> LB[10.10.10.252:443]
    LB --> TLS[websecure / wildcard-k8s]
    TLS --> Route[HTTPRoute hostname and path match]
    Route --> Service[Backend Service port]
    Service --> Ready[Ready EndpointSlice address]
    Ready --> Pod[Application pod]
```

Traefik shares `.252` with Syncthing through MetalLB's `homelab-gateway` sharing
key. Their ports differ. AdGuard uses `.251`; the two-address pool is fully
allocated. A LoadBalancer shortage is not repaired by changing an HTTPRoute.

## A hostname returns 404

```sh
kubectl -n traefik get gateway traefik-gateway -o yaml
kubectl get httproutes -A
kubectl -n ghost describe httproute ghost
curl -I --resolve harish2k01.in:443:10.10.10.252 https://harish2k01.in/
```

Use the hostname and HTTPRoute listed in the [network reference](Live-network-reference)
for the affected service; the Ghost command is the concrete example. The Gateway
should be Accepted/Programmed, and its route should have Accepted=True and
ResolvedRefs=True for the intended parent/listener. A 404 at Traefik usually
means no matching host/path/listener; a 404 returned by the backend means the
request already crossed the gateway. Compare backend logs before changing routes.

## TLS fails before an HTTP response

```sh
kubectl -n traefik get certificate wildcard-k8s
kubectl -n traefik describe certificate wildcard-k8s
kubectl get clusterissuer letsencrypt-cloudflare
kubectl -n traefik get service traefik -o wide
```

Check the client's SNI name against certificate SANs, then certificate Ready and
expiry, then the Gateway's certificate reference. Use the exact LAN-resolved
hostname test to separate origin TLS from Cloudflare edge TLS. Do not use an
insecure curl flag as evidence that certificate validation works.

## A route returns 502/503

Read the affected HTTPRoute's backend Service/port, then follow that namespace:

```sh
kubectl -n ghost get services,pods -o wide
kubectl -n ghost get endpointslices -l kubernetes.io/service-name=ghost
kubectl -n traefik logs deployment/traefik --since=10m --tail=100
```

An empty endpoint set points to backend readiness or a selector mismatch. A
resolved endpoint with connection errors points to the target port, protocol,
or backend process. Traefik's own ready pod does not establish backend health.
For public-only failures, check which tunnel origin the hostname selects: the
apex/wildcard `.xyz` rules point to `.200`, not directly to this gateway.

## Configuration and recovery

Routing is stateless configuration; certificate issuance state and referenced TLS
Secrets have their own controllers. Correct the owning [Traefik values](https://github.com/harish2k01/homelab-ops/blob/main/charts/traefik/values.yaml),
[Gateway manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/traefik),
or application's HTTPRoute in Git. Preserve the shared MetalLB address/ports and
check certificate references before replacing the gateway.

Continue with [Networking and access](Networking-and-access),
[cert-manager](Application-cert-manager), or [MetalLB](Application-metallb).
