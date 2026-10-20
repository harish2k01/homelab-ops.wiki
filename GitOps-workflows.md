# ⚙️ GitOps workflows

The delivery overhaul in [PR #265](https://github.com/harish2k01/homelab-ops/pull/265) was merged on 19 October 2026. This page describes that implementation and its current activation state. [Historical pipeline](Current-GitOps-workflows) preserves the behavior before the overhaul.

The live `olympus` environment still requires a reviewer. The first reconciliation
run failed before applying an Application because `gitops-pr-deployer` lacked
`projects, get, default`. [PR #266](https://github.com/harish2k01/homelab-ops/pull/266)
adds that scoped permission and moves planning ahead of the environment gate.
Until the follow-up is merged, even an empty plan enters the protected deployment
job. Existing approval rules are not removed by that follow-up.

The preview and reconciliation scripts share an Application planner in
`.github/scripts/gitops.py`. The planner evaluates both the previous and proposed
definitions, maps source and values changes to their consumers, and identifies
Application creation, modification, and removal.

## Preview

`GitOps PR Preview` runs for opened, updated, reopened, and ready-for-review PRs.
Its `preview` job uses `homelab-ops-runner` for repository-owned branches. Forks
receive a GitHub-hosted check without cluster credentials; a maintainer-owned
branch is needed for a cluster preview.

The workflow executes trusted scripts from the base revision. It constructs a
temporary merge commit to include newer base-branch changes, renders the complete
base and proposed configurations, and reads the live Argo CD inventory. It never
creates a temporary Application in the live cluster. Conflicting merges fail.

The preview update in PR #266 shows one question in the comment: **what would
change in the live cluster after syncing this PR?** Its summary lists resources
added, removed, and modified per Application. Each Application expands to one
compact field-level `dyff` for modifications. Added and removed resources show
their rendered YAML fields with `+` or `-` prefixes, including workload, storage,
service, and route configuration. Secret values and runtime metadata are omitted.
This expanded addition/removal display takes effect when [PR #281](https://github.com/harish2k01/homelab-ops/pull/281) is merged.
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
reuse the live chart version. Resource pruning and explicit retention decisions
are accounted for, so keeping workloads after deleting an Application does not
appear as deleting those workloads.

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

## Reconciliation

`GitOps Reconcile` runs on every `main` push and supports manual dispatch from
`main`. Deployment jobs use `homelab-ops-runner`; independent result reporting uses
a GitHub-hosted runner. Merge is the release authorization; there is no separate
pre-merge deployment command.

The workflow serializes runs without canceling an active deployment. It resolves
current `main` and the last successful reconciliation as the comparison range.
Pending runs may coalesce, but their changes remain in that range. The first push
run starts at its push's previous revision. Non-deployment pushes are no-ops unless
they also carry pending changes from an earlier unsuccessful reconciliation.

Before deployment setup, the resolver saves that baseline in an artifact retained
for 90 days. Until the first successful reconciliation, retries recover the oldest
pending baseline so a failed initial run cannot lose earlier changes. If recovery
data is unavailable, dispatch with a full `initial_base` commit SHA; the workflow
fails with recovery instructions rather than silently selecting a newer baseline.

Before each write, the script checks that `main` has not advanced. Superseded runs
fail and leave reconciliation to the next queued run. Application source revisions
remain declared in Git; tracking `main` means following the accepted branch, not
deploying an immutable snapshot of an earlier PR.

Application definitions are applied through Argo CD. Applications already synced
and healthy need no additional sync request. Others receive a sync request,
including a rerun after a previous failure. Existing operations finish before a
new sync is requested; they are never terminated to make room for this workflow.
Success requires synced and healthy status. Diagnostics distinguish persistent
drift from unhealthy resources and include failed resources and Argo conditions.

Results are saved after each Application. Failures do not stop independent apps;
dependent apps are marked not attempted. Downloads and reads have bounded retries,
while ambiguous writes are retried through a fresh workflow run. The workflow has
an overall execution budget, and exhausted work is reported explicitly.

Full results are retained for 30 days. Merged PRs in the comparison range receive
the reconciliation report, and direct image-version updates receive workflow
summaries. A manual `reconcile_all` dispatch is an explicit full reconciliation,
including currently absent declared Applications; it defaults to false.

### No-op planning follow-up

PR #266 adds an ARC planning job without the deployment environment or cluster
credentials. It uses the shared planner in dry-run mode. No affected Applications
means `deploy` is skipped: no environment approval is requested, a no-change
report is published, and the successful cursor advances only for the checked
event revision. Invalid plans fail before approval. Affected Applications,
including pending work from failed runs, still enter `olympus` and follow its
reviewer protection. A values-file edit can count as affected work even if Argo
has already auto-synced it; this is Application planning, not a bypass based on
cached live health.

## Dependencies and removals

`gitops-policy.yaml` defines named Application dependencies and deletion decisions:

```yaml
dependencies:
  example-workload: [example-controller]
deletions:
  retired-workload: retain
```

Dependencies must be synced and healthy before a dependent Application runs.
Applications with lower `argocd.argoproj.io/sync-wave` values run first; a failure
in a lower wave blocks higher waves. Cyclic ordering fails during planning.

Removing an Application without an explicit deletion decision fails the preview.
`retain` removes the Application without cascading into its workloads; `delete`
removes the Application and its managed resources. Renames appear as removal and
creation, with ownership collisions reported. A transfer of existing resources
between identities may need staged changes.

## Credentials and configuration

| Location | Name | Purpose |
|---|---|---|
| Repository secret | `ARGOCD_SERVER` | Argo CD endpoint |
| Repository secret | `ARGOCD_AUTH_TOKEN` | Read-only preview access |
| Repository secrets | `FRIDAY_PA_APP_ID`, `FRIDAY_PA_PRIVATE_KEY` | PR comment publication |
| `olympus` environment secret | `ARGOCD_DEPLOY_AUTH_TOKEN` | Application reconciliation |

The `olympus` environment preserves deployment credential scope. Merge-authorized
deployment uses that environment without a required-reviewer gate. If an existing
environment retains reviewers, GitHub still holds its deployment jobs for approval.

The preview account needs Application list/get, live-manifest access, and cluster
get access for capability discovery. The deployment account needs Application
get/create/update/sync/delete access for managed Applications and get access to
their AppProject (currently `default`). The GitHub App needs
PR comment write access. The image updater uses its caller's GitHub App to commit
published image identities and remains a trusted release route.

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
It does not change the read-only preview account or the deployment approval gate.

For a generic `gRPC status 2` from an older preview script, inspect the API server's
finished-call errors for the underlying Kubernetes denial. Newer scripts classify
RBAC denials without publishing raw error text that might contain resource values.
After correcting and reconciling permissions, rerun the affected PR preview; a
passing preview of the fix PR alone does not validate the originally failing chart.
