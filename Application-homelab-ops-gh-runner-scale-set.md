# 🛠️ homelab-ops-runner

This scale set supplies ephemeral GitHub Actions workers for
[`harish2k01/homelab-ops`](https://github.com/harish2k01/homelab-ops). A workflow in that repository selects it
with `runs-on: homelab-ops-runner`. Registering this set does not make it available to
other repositories: each set has its own GitHub registration.

## How a job reaches a worker

GitHub job → scale-set listener → ARC controller → ephemeral runner pod in
`arc-systems` → job completion → worker deletion. The listener remains available
while worker capacity scales between **zero and three**. Zero idle worker pods
is normal; a queued job with a healthy listener should cause worker creation.

This set uses **ordinary runner pod with native tools**. Its registration uses Secret `arc-github-app`, and ARC
reconciliation is handled by Deployment `arc-gha-rs-controller`. Worker containers
request 500m CPU/1Gi memory and limit 1500m CPU/2.5Gi memory. Jobs compete for node
capacity even when the set has not reached its three-worker limit.

## A workflow stays queued

First check that GitHub is waiting for this exact runner label, rather than for
environment approval, another concurrency-group run, or a dependency job:

```sh
gh run list -R harish2k01/homelab-ops --limit 5
kubectl -n arc-systems get autoscalingrunnerset homelab-ops-runner -o wide
kubectl -n arc-systems get pods -l actions.github.com/scale-set-name=homelab-ops-runner -o wide
kubectl -n arc-systems get ephemeralrunnersets,ephemeralrunners
```

The scale-set object should exist, its listener should be Running/ready, and a
queued authorized job should produce an ephemeral runner. If no object exists,
check Argo Application `homelab-ops-gh-runner-scale-set` and its chart retrieval first. If the set exists
but no listener is ready, describe that listener and inspect ARC logs:

```sh
kubectl -n argocd get application homelab-ops-gh-runner-scale-set
kubectl -n arc-systems logs deployment/arc-gha-rs-controller --since=15m --tail=150
kubectl -n arc-systems get secret arc-github-app -o name
```

The last command checks only credential-resource existence. A missing Secret,
GitHub App installation that cannot access `harish2k01/homelab-ops`, or registration/rate-limit
errors require different fixes. Recreating worker pods cannot repair GitHub App
permissions. The common investigation is in [CI and runners](CI-and-runners).

## A worker appears but never starts the job

```sh
kubectl -n arc-systems get pods -l actions.github.com/scale-set-name=homelab-ops-runner -o wide
kubectl -n arc-systems get events --sort-by=.lastTimestamp
```

Use the worker name from that output with `kubectl -n arc-systems describe pod`.
`FailedScheduling` points to capacity, affinity, or taints; `ImagePullBackOff`
points to the named registry/image; repeated container termination needs the
specific container's current and previous logs. A Running listener is not proof
that the worker has registered and accepted the queued job. Check the GitHub job
log for the worker name once execution starts.

## A step expects Docker or an installer stalls

This runner has no Docker daemon configured. Native binaries and JavaScript or
composite actions work here; `docker://` actions and Docker builds need a suitable
runner/template. For homelab GitOps, Helm, Argo CD, dyff, actionlint, and yq use
native installers rather than Docker-based actions.

Read the failed step before changing ARC. Installer checksum errors indicate an
unexpected/incomplete asset. Curl timeout/DNS/TLS errors identify the download
boundary. The repository's pinned installers have retries/time limits and verify
checksums; keep failures explicit rather than accepting a partial binary.

## Preview cannot read Argo CD

The trusted preview runs here using the read-only `gitops-preview` account.
Check the failed step for an endpoint/authentication error before changing ARC.
The preview uses repository credentials and does not enter a deployment environment
or request an application sync. No main-push deployment job should be queued on
this runner; the former `GitOps Reconcile` workflow was retired.

For native-comparison RBAC or API-server memory failures, follow
[GitOps preview troubleshooting](GitOps-workflows). A ready runner cannot repair
an Argo API permission denial. Preserve the distinction between Argo account
permissions and the API server's Kubernetes dry-run identity.

## Change or recover this set

Edit [charts/actions-runner-controller/gha-runner-scale-set/homelab-ops-values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/actions-runner-controller/gha-runner-scale-set/homelab-ops-values.yaml) and review the resulting Application change through
GitOps. The Application definition is [argocd-apps/gh-runner-scale-set-homelab-ops.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/gh-runner-scale-set-homelab-ops.yaml).
Preserve the `homelab-ops-runner` label unless the consuming workflows change with it.
Before replacing registration credentials, check the GitHub App installation and
Secret delivery path; never put the credential in values or job logs. Removing
the controller affects all sets, so investigate this listener/worker first when
only `harish2k01/homelab-ops` is affected.

Related: [ARC controller](Application-gh-runner-scale-set-controller),
[CI and runners](CI-and-runners), [Secrets and identity](Secrets-and-identity).
