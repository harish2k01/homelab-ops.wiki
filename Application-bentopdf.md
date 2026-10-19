# 📄 BentoPDF document tools

BentoPDF serves browser-based PDF tools at **https://bentopdf.k8s.harish2k01.xyz**, namespace `bentopdf`. The deployment serves the frontend, with no database or PVC. A broken PDF operation can be a browser/input issue even while the Kubernetes workload is healthy.

## Request and document path

HTTPRoute `bentopdf` → Service `bentopdf:80` → Deployment `bentopdf` on container port 8080. Document operations are designed to run in the browser; inspect its console/network panel for processing failures instead of searching for a server-side queue. Client downloads/browser storage are outside Kubernetes, so absence of a PVC is not a complete statement about document retention.

## Site will not load

```sh
kubectl -n bentopdf get deployment bentopdf
kubectl -n bentopdf get endpointslice -l kubernetes.io/service-name=bentopdf
kubectl -n bentopdf logs deployment/bentopdf --tail=100
kubectl -n bentopdf get httproute bentopdf -o yaml
kubectl -n bentopdf port-forward service/bentopdf 8080:80
```

Open `http://127.0.0.1:8080`. A working direct frontend with failed HTTPS points to routing/access/TLS. No ready endpoint points to readiness/image startup. Check route `Accepted`/`ResolvedRefs` before changing the Deployment.

## Page loads but a PDF action fails

Try a small known-good PDF and capture the browser error. If it succeeds, investigate the original file's size, encryption/features, and browser memory. Failed JavaScript/WASM/assets require comparing their responses through the normal hostname with direct backend access. Old cached assets after an upgrade can explain a client-specific failure. Server logs may show asset requests; browser processing errors need not appear there.

## Recovery

Redeploy the pinned image/chart after fixing the failed image-pull or routing path. This deployment has no application database/volume to restore. Original documents/downloaded results must come from their own locations. [Networking](Networking-and-access) explains the shared ingress path.

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/bentopdf.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/bentopdf/values.yaml).
