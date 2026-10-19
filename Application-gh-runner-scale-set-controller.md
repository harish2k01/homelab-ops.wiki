# 🛠️ ARC controller

The controller manages all eight repository-specific GitHub runner scale sets in
`arc-systems`. It watches desired runner capacity and creates listeners and
ephemeral worker resources. It does not execute every workflow itself: the
repository's scale set supplies the actual worker pod.

The Deployment and ServiceAccount are both `arc-gha-rs-controller`. Scale sets
reference GitHub registration Secret `arc-github-app`. The controller's Kubernetes
permissions and that Secret's GitHub App permissions are different failure
boundaries.

```mermaid
flowchart LR
    GH[GitHub queued job] --> Listener[Repository scale-set listener]
    Listener --> Capacity[Desired worker capacity]
    ARC[arc-gha-rs-controller] --> Worker[Ephemeral runner pod]
    Capacity --> ARC
    Worker --> Job[Workflow steps]
```

## All runner repositories stop receiving workers

```sh
kubectl -n arc-systems get deployment arc-gha-rs-controller
kubectl -n arc-systems get pods -o wide
kubectl -n arc-systems get autoscalingrunnersets
kubectl -n arc-systems logs deployment/arc-gha-rs-controller --since=15m --tail=150
kubectl -n arc-systems get events --sort-by=.lastTimestamp
```

The controller should have a ready replica and each set should have a listener.
If the controller is unready, describe its pod and inspect the failing container.
If it is ready but reports API authorization errors, identify whether the rejected
operation is Kubernetes resource creation or GitHub registration. Replacing
workers will not correct the relevant RoleBinding or GitHub App installation.

If only one repository is affected, begin with its listener and
[repository-specific guide](CI-and-runners). A healthy set can have zero idle
workers because every set permits scaling to zero. Check the GitHub job's
environment/concurrency state before treating a queue as missing capacity.

## Controller works but a new scale set does not appear

```sh
kubectl -n argocd get application gh-runner-scale-set-controller
kubectl get crd autoscalingrunnersets.actions.github.com
kubectl -n arc-systems get secret arc-github-app -o name
```

Check the new set's own Argo Application and source retrieval next. A CRD's
presence establishes that the API type exists, not that the controller and
registration work. The Secret check above prints only its name. Inspect GitHub
App installation permissions in GitHub when registration is rejected; do not
copy credential values into logs or values files.

## Change and recovery boundary

The controller is stateless coordination infrastructure; runner job workspaces
are ephemeral. Replacing the controller can interrupt capacity reconciliation
for every repository, while changing an individual scale set has narrower
scope. Fix its owning [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/actions-runner-controller/gha-runner-scale-set-controller/values.yaml)
and [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/gh-runner-scale-set-controller.yaml)
through GitOps. Preserve GitHub registration and Secret delivery when recovering
the cluster; an empty controller installation cannot reconstruct external GitHub
App credentials.
