# 🧩 FlareSolverr — internal browser-challenge helper

FlareSolverr supplies a browser-based HTTP solver to clients that explicitly configure it. It runs without a persistent volume or public HTTPRoute; it does not download media or manage indexers itself.

## Connection and storage reference

| Item | Address or setting |
| --- | --- |
| Namespace / workload | `media` / Deployment `flaresolverr` |
| Internal endpoint | `http://flaresolverr.media.svc.cluster.local:8191` |
| Browser access | No HTTPRoute; cluster-internal helper |
| Configuration | No persistent configuration claim |

## How this deployment is arranged

This deployment is deliberately an ephemeral internal helper: no configuration PVC and no browser hostname. Prowlarr must opt in through its proxy configuration. The helper is available over the Service network and does not need access to the NFS media or application configuration databases.

## Prowlarr reports a solver or challenge error

First check the configured proxy URL and associated tags in Prowlarr: `http://flaresolverr.media.svc.cluster.local:8191`. An installed helper does not attach itself to an indexer. Check that the problematic indexer actually selects that proxy.

```sh
kubectl -n media get pods -l app.kubernetes.io/instance=flaresolverr
kubectl -n media get svc flaresolverr
kubectl -n media get endpointslices -l kubernetes.io/service-name=flaresolverr
kubectl -n media logs deploy/flaresolverr --tail=150
kubectl -n media port-forward svc/flaresolverr 18191:8191
```

Expect a ready endpoint on TCP 8191. While port-forward runs, open `http://localhost:18191/` or run `curl http://localhost:18191/`. A ready response establishes that the helper process is reachable; it does not establish that a particular website challenge can be solved. Stop the port-forward with Ctrl+C.

Correlate the Prowlarr test time with FlareSolverr logs. No corresponding request suggests URL, network or tag selection trouble. A browser launch error or crash is a helper/pod problem. A request reaching the helper and ending with challenge/timeout failure is a site-specific compatibility or timeout problem; inspect that result before increasing timeouts.

## Restarts, slow solves and lost sessions

```sh
kubectl -n media describe pod -l app.kubernetes.io/instance=flaresolverr
kubectl -n media top pod -l app.kubernetes.io/instance=flaresolverr
```

Events, termination reason and resource use distinguish scheduling, image and browser resource failures. `top` requires the metrics API; an unavailable metrics response is not proof of an idle process. The repository sets no explicit CPU/memory requests or limits for this workload. Browser activity can consume substantially more resources than the idle helper.

`LOG_LEVEL=info`, `LOG_HTML=false` and `CAPTCHA_SOLVER=none` are intentional values. There is no persisted configuration claim, so do not expect browser sessions to survive pod replacement. Do not enable HTML logging casually: page contents or cookies can contain sensitive session data.

Sources: [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/flaresolverr.yaml), [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/flaresolverr/values.yaml). Related: [Media services](Media-services), [Live storage reference](Live-storage-reference), [Networking and access](Networking-and-access).
