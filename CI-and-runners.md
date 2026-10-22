# 🛠️ Delivery and GitHub Actions runners

A published image reaches a workload through two systems: the application
repository builds/releases it, then desired image configuration changes in
homelab-ops and Argo CD reconciles Kubernetes. ARC supplies temporary workers for
those jobs. This chapter explains that flow and distinguishes runner scheduling,
workflow concurrency, registry access, and read-only Argo preview permissions.

```mermaid
flowchart LR
    Source[Application repository] --> Worker[Repository ARC runner]
    Worker --> Image[Published image]
    Image --> Update[Reusable version updater]
    Update --> Git[homelab-ops desired image reference]
    Git --> Argo[Argo CD reconciliation]
    Argo --> Workload[Kubernetes workload]
```

## Repository-scoped ARC deployment

Actions Runner Controller runs in `arc-systems`; the configured controller ServiceAccount is `arc-gha-rs-controller`. Each runner scale set has its own Argo CD Application, OCI chart source, repository registration URL, and values file. Scale sets use the `arc-github-app` Secret. Registration is scoped to an individual GitHub repository, so the runner name in `runs-on` must match the scale set available to that repository.

| Repository | Runner scale-set name | Container mode |
| --- | --- | --- |
| homelab-ops | `homelab-ops-runner` | Ordinary runner pod; no explicit DinD mode |
| helm-charts | `helm-charts-runner` | Ordinary runner pod; no explicit DinD mode |
| Portfolio | `portfolio-runner` | DinD |
| portfolio-next | `portfolio-next-runner` | DinD |
| portfolio-tracker | `portfolio-tracker-runner` | DinD |
| papervault | `papervault-runner` | DinD |
| railwatch | `railwatch-runner` | DinD |
| tech-bytes-playground | `tech-bytes-playground-runner` | DinD |

Each checked-in set has `minRunners: 0` and `maxRunners: 3`. Idle capacity can scale to zero, so a queued job may need time for registration and pod creation. The runner container uses `ghcr.io/actions/actions-runner:latest`, requests 500 millicores and 1 GiB memory, and limits 1500 millicores and 2.5 GiB memory. Refer to the values source before changing resource assumptions.

## DinD and build networking

The application build sets enable `containerMode.type: dind`, allowing ARC to generate its Docker-in-Docker pod wiring. The `homelab-ops` set does not need Docker merely to render Kubernetes resources or call Argo CD. Commented sample pod specifications in the longer values files are examples, not active configuration.

The checked-in runner values do **not** set an explicit Docker MTU. If a build repository configures BuildKit host networking or a Docker MTU, that setting belongs to its workflow or runner customization and must be checked there. Do not infer that an MTU or BuildKit option is applied to every runner simply because all sets use ARC. For registry resets, investigate pod network MTU, the DinD bridge, BuildKit's network, DNS, and registry authentication separately.

The compact newer values explicitly disable runner pod ServiceAccount-token automounting. That setting must be assessed per set; a GitHub runner is not automatically a Kubernetes administrative client. Privileged DinD execution, repository trust, and workflow permissions remain separate boundaries from the controller's registration permissions.

## Releases and GitOps updates

Application repositories build and publish their images, then can call this repository's reusable version updater. The updater modifies the application's local `values.yaml` image tag/digest and `Chart.yaml` appVersion, and commits the resulting desired state using GitHub App authorization. Publishing an image alone does not change a Deployment; the desired reference must change and Argo CD must reconcile it.

homelab-ops uses `homelab-ops-runner` for trusted PR previews and validation.
Fork checks use GitHub-hosted runners without infrastructure credentials. The
preview reads Argo CD and publishes added/removed/modified resources; it does not
apply an Application, request sync, or enter a deployment environment.

After an image-reference commit, existing Argo CD Applications independently
follow their sources and automated-sync settings. New Application definitions
need registration through an Argo-managed parent/ApplicationSet or an operator;
Actions does not register them. Removing a file does not itself delete its live
Application. See [PR previews and Argo CD delivery](GitOps-workflows) for the
ownership and lifecycle checks.

The legacy main-push `GitOps Reconcile` workflow was disabled on 21 October 2026
and its deployment source has been removed. Old approval and deployment-account errors belong to that
retired path; they are not prerequisites for a current preview.

## Preview startup and tool caching

A local affected-Application plan runs before Kubernetes tooling or cluster
access. A documentation-only change with no affected Applications finishes with
an explicit no-comparison result; it does not wait for an Argo API check. A real
configuration change continues to rendering and live comparison.

Argo CD and dyff use pinned Linux amd64 downloads. Cache keys include the tool
version, runner platform, and trusted installer code; each cached binary/archive
is checked against its trusted SHA-256 before use. A missing or corrupt entry
is downloaded again and verified before installation. Cache service failure can
cost startup time but does not bypass integrity checks. Python dependencies also
use the setup-python pip cache. These caches hold tools, not tokens or live
manifest snapshots.

A slow live preview should be investigated separately from download time. It
reads lightweight ownership inventories across Applications, then full manifests
only for affected ones; CRD definitions are fetched lazily for missing scope or
cluster identity. Blocked native comparisons retain verified changes and explicit
unverified counts. See [preview interpretation](GitOps-workflows) before rerunning
an API or immutable-field failure.

## 🔎 Queue and execution troubleshooting

```sh
kubectl -n arc-systems get deployment,pods
kubectl -n arc-systems get autoscalingrunnersets.actions.github.com
kubectl -n arc-systems get ephemeralrunnersets.actions.github.com
kubectl -n arc-systems get events --sort-by=.lastTimestamp
```

For a job with no runner pod, check repository registration, scale-set name, listener health, GitHub App permissions, and capacity. For a Pending pod, check scheduling and resource requests. For a running pod whose job cannot use Docker, check that the set actually enables DinD and that its daemon becomes ready. Authentication `403` responses from GHCR are not explained by changing MTU; verify package visibility and the credentials authorized to read that chart or image.

Sources: [ARC controller values](https://github.com/harish2k01/homelab-ops/blob/main/charts/actions-runner-controller/gha-runner-scale-set-controller/values.yaml), [runner values](https://github.com/harish2k01/homelab-ops/tree/main/charts/actions-runner-controller/gha-runner-scale-set), [homelab runner Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/gh-runner-scale-set-homelab-ops.yaml), [version updater](https://github.com/harish2k01/homelab-ops/blob/main/.github/workflows/update-version.yaml).
