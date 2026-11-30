# 📦 Verdaccio — npm cache for CI

[Verdaccio](https://verdaccio.org) is a read-only cache of `registry.npmjs.org` for the self-hosted GitHub Actions runners. `npm ci` in runner jobs downloads packages through it, so repeated builds reuse cached tarballs instead of fetching them from npm each time.

It runs in `verdaccio` from the upstream `verdaccio` chart, with an 8 GiB Longhorn volume:

| Setting | Value |
|---|---|
| Uplink | `https://registry.npmjs.org/`; package metadata is reused for 10 minutes |
| Access | Anyone can read; **nobody can log in, publish or unpublish** |
| `npm audit` | Forwarded to npmjs |
| Memory | 1 GiB request, 4 GiB limit (Node heap 3 GiB) for large metadata documents |
| Network | NetworkPolicy admits `arc-systems` (runners) and `traefik` only |
| UI | `https://verdaccio.k8s.harish2k01.xyz` |

**The volume is only a cache**: losing it means the next runs download from npmjs again.

## When `npm ci` fails or is slow in a runner job

```sh
kubectl -n verdaccio get pods,pvc
kubectl -n verdaccio logs deploy/verdaccio --tail=100
```

Upstream errors (`ETIMEDOUT`, `EAI_AGAIN`, 5xx from npmjs) mean Verdaccio could not reach npm; the job reports them as registry errors. A pod restarted with `OOMKilled` means a very large package document exceeded the heap: raise the memory limit and `--max-old-space-size` together. A `403` on publish is expected: this registry never accepts publishes.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/verdaccio/values.yaml), [NetworkPolicy](https://github.com/harish2k01/homelab-ops/blob/main/charts/verdaccio/networkpolicy.yaml), [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/verdaccio.yaml), [CI and runners](CI-and-runners).
