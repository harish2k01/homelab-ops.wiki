# ⚙️ PR previews and Argo CD delivery

GitHub Actions shows the resource changes proposed by a pull request. It does not
apply manifests, create or delete Applications, request a sync, or wait for
deployment health. The former `GitOps Reconcile` workflow was disabled on
21 October 2026; [PR #289](https://github.com/harish2k01/homelab-ops/pull/289)
removes its workflow, apply implementation, and dedicated deployment account. This page describes the replacement preview-only design.

Existing Argo CD Applications continue following their configured sources and
automated-sync policies independently of GitHub Actions. Merging a values change
can therefore reach an existing Application through Argo CD without an Actions
deploy job. Read the lifecycle table below before adding or removing an
Application definition.

## Preview

`GitOps PR Preview` runs for opened, updated, reopened, and ready-for-review PRs.
Its `preview` job uses `homelab-ops-runner` for repository-owned branches. Forks
receive a GitHub-hosted check without cluster credentials; a maintainer-owned
branch is needed for a cluster preview.

The workflow executes trusted scripts from the base revision. It constructs a
temporary merge commit to include newer base-branch changes, renders the complete
base and proposed configurations, and reads the live Argo CD inventory. It never
creates a temporary Application in the live cluster. Conflicting merges fail.

The preview comment answers one question: **what would
change in the live cluster after syncing this PR?** Its summary lists resources
added, removed, and modified per Application. Each Application expands to one
compact field-level `dyff` for modifications. Added and removed resources show
their rendered YAML fields with `+` or `-` prefixes, including workload, storage,
service, and route configuration. Secret values and runtime metadata are omitted.
No-change results are explicit. There are no visible commit IDs, separate base
comparison, or empty Application-configuration sections.

```mermaid
flowchart TD
    PR[Proposed Application and values] --> Render[Render complete desired resources]
    Render --> Predict[Argo CD native dry-run prediction]
    Live[Live Application and managed resources] --> Predict
    Predict --> Diff[Field differences and lifecycle decisions]
    Diff --> Comment[Added / removed / modified after sync]
```

Existing managed resources use Argo CD's native server-side dry-run comparison,
so API defaults are not shown as fields that would be removed. The complete
proposed chart and values are rendered locally first; the comparison does not
reuse the live chart version. Resource pruning and explicit retention decisions are included in the prediction.
Removing an Application file is not a cluster deletion request; the lifecycle
section below explains that boundary.

The comment compares against the cluster as it exists when the preview runs.
That includes existing drift which syncing the proposed configuration would
correct. If Argo already applied the same desired state, the preview can report
no resource changes. It is not a guarantee about admission or controller behavior
after the observation.

The base render, Application-definition comparison, resolved source versions, and
full results remain in the **Full diff** artifact for diagnosis. They are not
repeated in the comment. The comparison covers every affected Application; comment
size limits affect presentation only. Artifacts are retained for seven days.

Render/download/authentication errors, unsupported source options, invalid resource
objects, duplicate Application identities, unmapped deployment files, ownership
collisions, dependency cycles, and missing deletion decisions produce failures.
Secret contents and inline Application inputs are redacted before publication.

New revisions mark previous output stale. Publishing checks the current PR head
so an older run cannot replace a newer preview. Legacy per-app rendering comments
and deployment-approval instructions are retired when a new preview starts.

### Rendering support and boundaries

| Source | Behavior |
|---|---|
| Helm repository or OCI chart | Exact proposed version, downloaded archive identity, proposed values and parameters |
| Local Helm chart | Exact Git snapshot; dependencies rebuilt from `Chart.lock` |
| Multi-source Application | Ordered sources and `$values` references resolved together; later sources take precedence |
| Git source | Branch/tag resolved to a commit; this repository's default branch uses the evaluated snapshot |
| Plain directory | YAML/JSON resources with supported directory options |
| Kustomize directory | `kubectl kustomize`; Application-level overrides fail explicitly |
| Plugin, Jsonnet, unsupported source setting | Explicit failure rather than an approximate successful preview |

Helm's Kubernetes version and API capabilities come from Argo CD cluster
information unless explicitly configured. Resource scope has no static kind
whitelist: the renderer gathers live Argo resource identities and live CRD
definitions, renders all affected Applications, and registers their CRDs before
normalizing namespaces. A chart can therefore introduce a new cluster-scoped or
namespaced custom resource, including a CRD provided by another affected
Application. Kubernetes API discovery supplies scope for kinds absent from that
evidence, such as transient hook Jobs. Unknown or conflicting scope fails the
preview instead of guessing a namespace.

Local rendering cannot certify all future admission/schema or controller effects.
Native prediction uses the existing Application's destination, project, and
comparison policy. Changes to those settings fail explicitly rather than using
the wrong live policy. New resources are shown as additions; they are not created
to test the preview. Ownership checks cover
resources visible in Argo CD's inventory; unmanaged cluster objects are outside
that inventory. Chart randomness can produce changes between renders, particularly
for generated credentials; secret values remain redacted.

## What happens after merge

```mermaid
flowchart TD
    PR[Pull request] --> Preview[ARC resource preview]
    Preview --> Comment[Added / removed / modified comment]
    PR --> Merge[Merge accepted source changes]
    Merge --> Sources[Git/chart sources tracked by existing Applications]
    Sources --> Argo[Argo CD auto-sync where configured]
    Argo --> Kubernetes[Kubernetes and operator controllers]
    Files[New or removed Application YAML] --> Registration[Parent Application or operator registration]
    Registration --> Argo
```

There is no GitHub deployment approval step in this design. A no-change preview
finishes with no resource changes; a changed preview still only publishes review
output. A disabled legacy run or historical check is not evidence of a currently
required deployment approval.

| Change | Actual lifecycle after merge |
|---|---|
| Values/templates/manifests tracked by an existing Application | Argo CD detects the source change and follows that Application's sync/prune/self-heal settings. Check its conditions and health. |
| Existing Application YAML changes chart revision, sources, or destination | Its live Application spec must be updated by an Argo-managed parent/ApplicationSet or an operator. Merely committing YAML does not update the live spec. |
| New file under `argocd-apps/` | Actions previews it but does not register it. A configured parent/ApplicationSet or an operator must create the Application. |
| Removed file under `argocd-apps/` | Actions does not delete the live Application or its workloads. Inspect its actual owner, parent pruning, and finalizers before intentional removal. |

The preview compares rendered intent against live state. It predicts resource
changes; it does not prove the Application is registered or that any lifecycle
action will execute. In particular, a chart-version change shown in a PR still
needs the live Application definition to receive that revision through its owner.

## Application ordering and removal

`gitops-policy.yaml` keeps planning dependencies and explicit removal decisions:

```yaml
dependencies:
  example-workload: [example-controller]
deletions:
  retired-workload: retain
```

These are **prediction inputs only**. The planner validates ordering and rejects
cycles or a removed Application without a decision. `retain` models removal of
the Application while keeping its workloads; `delete` models removal with its
managed resources. Neither value schedules or authorizes a cluster write.
Renames are modeled as removal plus creation and can expose ownership conflicts.

Actual ordering and deletion belong to Argo CD's parent/ApplicationSet ownership,
sync policy, pruning, and finalizers, or to an intentional operator procedure.
An entry in this policy file does not configure those controls. Before retiring
an Application, identify its owner and finalizer, decide which data and resources
to retain, and establish backups and recovery. Check the actual operation's result
rather than interpreting the preview as proof that removal happened.

## Credentials and configuration

| Location | Name | Purpose |
|---|---|---|
| Repository secret | `ARGOCD_SERVER` | Argo CD endpoint |
| Repository secret | `ARGOCD_AUTH_TOKEN` | Read-only preview access |
| Repository secrets | `FRIDAY_PA_APP_ID`, `FRIDAY_PA_PRIVATE_KEY` | PR comment publication |

The preview account needs Application list/get, live-manifest access, and cluster
get access for capability discovery. It does not need Application create, update,
sync, or delete permissions. The GitHub App needs PR comment write access. The
version updater uses its caller's GitHub App to commit published image identities;
that is a source update, not an Actions request to apply or sync the cluster.
No deployment token or protected deployment environment is used by the preview.

Optional repository variables are `ARGOCD_CORE`, `ARGOCD_GRPC_WEB`,
`ARGOCD_INSECURE`, and `ARGOCD_PLAINTEXT`. `GITOPS_KUBE_VERSION` and comma-separated
`GITOPS_API_VERSIONS` override capability discovery; Application Helm settings can
override/extend the rendering capabilities. Tool and dependency versions are pinned.

Scope discovery can use the ARC runner's existing in-cluster ServiceAccount. It
reads API discovery endpoints, not application Secrets or workload contents.
Local diagnosis can select `GITOPS_DISCOVERY_KUBECONFIG` and
`GITOPS_KUBE_CONTEXT`; `KUBECONFIG` is also respected. A different API endpoint
must prove cluster identity by matching a live CRD UID independently read through
Argo CD. Proposed resource metadata cannot authorize that match.
`GITOPS_DISCOVERY=false` disables this optional discovery; a missing scope then
remains a failure if live inventory and CRD definitions cannot establish it.

Branch protection can require `preview` and the validation jobs, with an up-to-date
base branch at merge time. Cluster-backed preview credentials are restricted to
repository-owned branches; fork validation runs on GitHub-hosted runners.

## 🛠️ Troubleshoot preview failures

### Connection drops or the API becomes unavailable

Check the Argo API server before retrying the PR. An out-of-memory restart closes
active comparison requests and can look like a network timeout. The API process
loads OpenAPI schemas and managed resources for native comparisons; idle memory
usage is not a useful peak-memory estimate. The configured server request is
256 MiB and its limit is 1 GiB.

```sh
kubectl -n argocd get pods -l app.kubernetes.io/name=argocd-server
kubectl -n argocd get pod -l app.kubernetes.io/name=argocd-server -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.status.containerStatuses[0].lastState}{"\n"}{end}'
kubectl -n argocd top pod -l app.kubernetes.io/name=argocd-server
```

If the last termination reason is `OOMKilled`, check that the server's resource
change has actually synced. Avoid repeatedly rerunning previews while the same
memory cap is still killing the process.

### Kubernetes rejects an RBAC resource during native comparison

The native dry-run uses the **Argo API server's Kubernetes identity**. Normal
synchronization uses the Application controller's identity. A controller capable
of deploying a ClusterRole does not prove that the API server can dry-run it.
Kubernetes applies its anti-escalation checks to dry-run operations too.

```sh
kubectl auth can-i escalate clusterroles --as=system:serviceaccount:argocd:argocd-server
kubectl auth can-i bind clusterroles --as=system:serviceaccount:argocd:argocd-server
kubectl auth can-i escalate roles --as=system:serviceaccount:argocd:argocd-server
kubectl auth can-i bind roles --as=system:serviceaccount:argocd:argocd-server
```

[PR #285](https://github.com/harish2k01/homelab-ops/pull/285) adds the dedicated
`argocd-server-native-diff-rbac` role and binding through `manifests/argocd`.
These checks should return `yes` after it is reconciled. This grants real
`bind` and `escalate` capabilities on Roles and ClusterRoles to `argocd-server`;
Kubernetes cannot restrict those verbs to dry-run requests. Together with that
server's existing patch permissions, this is powerful control-plane access.
It does not give the preview account Application-management permissions. The
preview-only workflow has no deployment approval gate.

For a generic `gRPC status 2` from an older preview script, inspect the API server's
finished-call errors for the underlying Kubernetes denial. Newer scripts classify
RBAC denials without publishing raw error text that might contain resource values.
After correcting and reconciling permissions, rerun the affected PR preview; a
passing preview of the fix PR alone does not validate the originally failing chart.
