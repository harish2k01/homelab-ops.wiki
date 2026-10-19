# 🌐 Current portfolio

The current site from `ghcr.io/harish2k01/portfolio-next`, configured with two replicas and an explicitly pinned image digest. It runs in namespace **`portfolio`**, not a namespace named after the Application. HTTPS hostname(s): **`harish2k01.xyz` and `portfolio.k8s.harish2k01.xyz`**.

## Delivery and request path

HTTPRoute `portfolio-next` → Service `portfolio-next:80` → Deployment `portfolio-next`. All portfolio variants use Traefik's `traefik-gateway` HTTPS listener. Their separate Service/route names keep development, v1, and current releases apart. No application database or PVC is declared for these deployments.

Argo CD selects a published Helm chart and combines it with `charts/portfolio-next/values.yaml`. Chart version, container tag, and running image digest are separate selections. For the current portfolio, the explicit digest in values pins the immutable image; changing only a tag while retaining an old digest may not select a new image. Build-generated content belongs to the application repository's release path rather than a runtime database in this cluster.

## Wrong release or stale content is served

```sh
kubectl -n portfolio get deployment portfolio-next -o jsonpath='{.spec.template.spec.containers[*].image}'
kubectl -n portfolio get pods -l app.kubernetes.io/instance=portfolio-next -o wide
kubectl -n portfolio get httproute portfolio-next -o yaml
```

Compare the selected image with the values and intended application release. The hostname must match this route and backend `portfolio-next`. Correct image with old content calls for inspecting build/release output and browser/edge caching before restarting pods. Development and v1 hostnames intentionally serve different releases.

## Gateway errors or intermittent requests

```sh
kubectl -n portfolio get endpointslice -l kubernetes.io/service-name=portfolio-next
kubectl -n portfolio logs deployment/portfolio-next --tail=100
kubectl -n portfolio port-forward service/portfolio-next 8080:80
```

Open `http://127.0.0.1:8080`. Ready endpoints and a working direct site point to Traefik/tunnel/DNS. Missing endpoints point to readiness, image-pull, or startup errors. On `portfolio-next`, check both replicas for the same selected image and readiness if failures are intermittent.

## Recovery and persistence

Select a previously working image/chart pair in Git and verify the intended hostname/content. There is no local application volume/database to restore; preserve the source/release assets that create the site. GitOps self-healing may overwrite a manual Deployment edit, so record recovery image selection in the correct variant's values file. See [GitOps delivery](GitOps-workflows) and [Networking](Networking-and-access).

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/portfolio-next.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/portfolio-next/values.yaml).
