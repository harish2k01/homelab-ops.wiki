# 🔐 Certificates and cert-manager

cert-manager runs its controller, cainjector, and webhook in `cert-manager`. The shared ClusterIssuer **letsencrypt-cloudflare** solves ACME DNS-01 challenges through Cloudflare. The controller checks propagation through **1.1.1.1:53** and **8.8.8.8:53**, avoiding LAN split-DNS answers.

The key certificate is **traefik/wildcard-k8s**. It writes Secret **wildcard-k8s-tls**, which the HTTPS Gateway listener uses. SAN coverage includes `*.k8s.harish2k01.xyz`, `harish2k01.in`, `umami.harish2k01.xyz`, `harish2k01.xyz`, and `v1.harish2k01.xyz`. A certificate does not publish a hostname or create a route.

## When a browser reports an expired or wrong certificate

```sh
kubectl -n traefik describe certificate wildcard-k8s
kubectl -n traefik get certificaterequest,order,challenge
kubectl describe clusterissuer letsencrypt-cloudflare
kubectl -n traefik describe gateway traefik-gateway
```

Check Ready, renewalTime, expiry, and the Gateway's certificate reference. If the Certificate is Ready but the browser sees something else, compare direct Traefik access with the tunnel/.200 origin path; another hop may terminate TLS. Use hostname-preserving tests from [Networking](Networking-and-access).

## When issuance or renewal stalls

```sh
kubectl -n cert-manager get deployment
kubectl -n cert-manager logs deployment/cert-manager --tail=100
kubectl -n traefik get events --sort-by=.lastTimestamp
```

Challenge messages distinguish Cloudflare API permissions from DNS propagation. An issuer Ready condition alone does not prove the current challenge succeeded. A failed webhook can block Certificate admission before ACME starts; inspect `cert-manager-webhook` and its endpoints.

Repair DNS/API access or the referenced credential through the normal secret process. Do not delete `wildcard-k8s-tls` as a renewal shortcut: it is serving many routes, and a replacement might not issue immediately. Do not publish controller logs without checking credential-bearing URLs.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/cert-manager/values.yaml), [issuer manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/cert-manager).
