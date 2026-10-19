# 🛠️ tech-bytes-playground-runner

This scale set supplies ephemeral GitHub Actions workers for
[`harish2k01/tech-bytes-playground`](https://github.com/harish2k01/tech-bytes-playground). A workflow in that repository selects it
with `runs-on: tech-bytes-playground-runner`. Registering this set does not make it available to
other repositories: each set has its own GitHub registration.

## How a job reaches a worker

GitHub job → scale-set listener → ARC controller → ephemeral runner pod in
`arc-systems` → job completion → worker deletion. The listener remains available
while worker capacity scales between **zero and three**. Zero idle worker pods
is normal; a queued job with a healthy listener should cause worker creation.

This set uses **Docker-in-Docker**. Its registration uses Secret `arc-github-app`, and ARC
reconciliation is handled by Deployment `arc-gha-rs-controller`. Worker containers
request 500m CPU/1Gi memory and limit 1500m CPU/2.5Gi memory. Jobs compete for node
capacity even when the set has not reached its three-worker limit.

## A workflow stays queued

First check that GitHub is waiting for this exact runner label, rather than for
environment approval, another concurrency-group run, or a dependency job:

```sh
gh run list -R harish2k01/tech-bytes-playground --limit 5
kubectl -n arc-systems get autoscalingrunnerset tech-bytes-playground-runner -o wide
kubectl -n arc-systems get pods -l actions.github.com/scale-set-name=tech-bytes-playground-runner -o wide
kubectl -n arc-systems get ephemeralrunnersets,ephemeralrunners
```

The scale-set object should exist, its listener should be Running/ready, and a
queued authorized job should produce an ephemeral runner. If no object exists,
check Argo Application `tech-bytes-playground-gh-runner-scale-set` and its chart retrieval first. If the set exists
but no listener is ready, describe that listener and inspect ARC logs:

```sh
kubectl -n argocd get application tech-bytes-playground-gh-runner-scale-set
kubectl -n arc-systems logs deployment/arc-gha-rs-controller --since=15m --tail=150
kubectl -n arc-systems get secret arc-github-app -o name
```

The last command checks only credential-resource existence. A missing Secret,
GitHub App installation that cannot access `harish2k01/tech-bytes-playground`, or registration/rate-limit
errors require different fixes. Recreating worker pods cannot repair GitHub App
permissions. The common investigation is in [CI and runners](CI-and-runners).

## A worker appears but never starts the job

```sh
kubectl -n arc-systems get pods -l actions.github.com/scale-set-name=tech-bytes-playground-runner -o wide
kubectl -n arc-systems get events --sort-by=.lastTimestamp
```

Use the worker name from that output with `kubectl -n arc-systems describe pod`.
`FailedScheduling` points to capacity, affinity, or taints; `ImagePullBackOff`
points to the named registry/image; repeated container termination needs the
specific container's current and previous logs. A Running listener is not proof
that the worker has registered and accepted the queued job. Check the GitHub job
log for the worker name once execution starts.

## Build steps cannot reach Docker or download packages

The ARC template creates a privileged `dind` sidecar and runner socket wiring.
Inspect the affected worker, not the listener:

```sh
# Set this to the worker name printed above, not a listener pod.
kubectl -n arc-systems logs <worker-pod> -c dind --tail=100
kubectl -n arc-systems exec <worker-pod> -c runner -- docker info
```

`docker info` should connect to the daemon. A missing socket/daemon is a runner
startup issue. A healthy daemon whose build cannot reach package registries is a
different boundary: compare pod DNS/egress with the nested Docker/BuildKit network,
then check proxy settings, MTU, and registry authentication. These values do not
declare a Docker MTU override. Do not apply an MTU copied from a different runner
without checking both interfaces. A registry `403` requires access/package
visibility investigation; it is not evidence of an MTU fault.

## Change or recover this set

Edit [charts/actions-runner-controller/gha-runner-scale-set/tech-bytes-playground-values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/actions-runner-controller/gha-runner-scale-set/tech-bytes-playground-values.yaml) and review the resulting Application change through
GitOps. The Application definition is [argocd-apps/gh-runner-scale-set-tech-bytes-playground.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/gh-runner-scale-set-tech-bytes-playground.yaml).
Preserve the `tech-bytes-playground-runner` label unless the consuming workflows change with it.
Before replacing registration credentials, check the GitHub App installation and
Secret delivery path; never put the credential in values or job logs. Removing
the controller affects all sets, so investigate this listener/worker first when
only `harish2k01/tech-bytes-playground` is affected.

Related: [ARC controller](Application-gh-runner-scale-set-controller),
[CI and runners](CI-and-runners), [Secrets and identity](Secrets-and-identity).
