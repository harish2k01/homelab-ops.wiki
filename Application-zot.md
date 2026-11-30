# 📦 zot — container image cache for CI

[zot](https://zotregistry.dev) is a pull-through cache for the self-hosted GitHub Actions runners in `arc-systems`. Runners pull Docker Hub and GHCR images through it, so repeated jobs don't download the same layers again or hit Docker Hub's rate limit. It replaced a hand-written `registry:3` mirror.

It runs in `zot` from the upstream `zot` chart, with an 8 GiB Longhorn volume:

| Upstream | Served at | Example |
|---|---|---|
| `registry-1.docker.io` | the root | `zot.zot.svc.cluster.local:5000/library/alpine` |
| `ghcr.io` | `ghcr.io/` prefix | `zot.zot.svc.cluster.local:5000/ghcr.io/actions/actions-runner` |

Images are fetched on demand the first time a runner asks for them. Garbage collection runs daily, and images nobody has pulled for two weeks are dropped. **The volume is only a cache**: losing it means the next jobs pull from upstream again.

A NetworkPolicy admits the runners and Traefik only. The web UI at `https://zot.k8s.harish2k01.xyz` lets you browse cached images; its route allows `GET` and `HEAD` only, so nothing can be pushed through it.

## When a runner job fails to pull an image

```sh
kubectl -n zot get pods,pvc
kubectl -n zot logs sts/zot --tail=100 | grep -i -E 'error|sync'
kubectl -n arc-systems get pods
```

Upstream errors in zot's log (rate limiting, DNS, TLS) mean zot could not fetch the image; the runner then sees a pull failure from the mirror. A full volume shows up as write errors: check the PVC usage in Longhorn, and lower the retention or grow the volume. Pulls from runners in other namespaces are blocked by the NetworkPolicy by design.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/zot/values.yaml), [NetworkPolicy](https://github.com/harish2k01/homelab-ops/blob/main/charts/zot/networkpolicy.yaml), [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/zot.yaml), [CI and runners](CI-and-runners).
