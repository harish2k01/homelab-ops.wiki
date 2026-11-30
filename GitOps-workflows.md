# ⚙️ PR previews and Argo CD delivery

GitHub Actions shows the resource changes proposed by a pull request. It does not
apply manifests, create or delete Applications, request a sync, or wait for
deployment health. The former `GitOps Reconcile` workflow and its deployment
account were removed in [PR #289](https://github.com/harish2k01/homelab-ops/pull/289).

**Merging to `main` is the deploy.** Since 1 December 2026 a root "app of apps",
`argocd-apps` ([bootstrap/argocd-apps.yaml](https://github.com/harish2k01/homelab-ops/blob/main/bootstrap/argocd-apps.yaml)),
syncs every file in `argocd-apps/` with pruning and self-heal. Adding, changing or
removing an Application file therefore registers, updates or deletes that
Application, and each Application syncs its own chart and values. Read the
[lifecycle table](#what-happens-after-merge) before adding or removing an
Application definition.

## Preview

`GitOps PR Preview` runs for opened, updated, reopened, and ready-for-review PRs.
Its `preview` job uses `homelab-ops-runner` for repository-owned branches. Forks
receive a GitHub-hosted check without cluster credentials; a maintainer-owned
branch is needed for a cluster preview.

The workflow resolves the current base revision and verifies that the PR head is current before executing trusted scripts. Publication rechecks both revisions; a moved base produces a stale-preview failure and requires a rerun. It constructs a
temporary merge commit to include newer base-branch changes, then runs a local
`--plan-only` preflight. With no affected Applications, the comment says that a
cluster comparison was not needed: Helm, kubectl, Argo CD, dyff, and cluster API
access are skipped. Python and source planning still run. Invalid or unmapped
changes fail planning rather than being called a no-op.

For affected Applications, it renders complete **proposed** configurations and
compares them with live resources. The previous chart is not downloaded/rendered
on the normal successful path. That avoids blocking an upgrade because an old
chart version has disappeared. It never creates a temporary Application in the
live cluster. Conflicting merges fail.

The preview comment answers one question: **what would
change in the live cluster after syncing this PR?** Its summary lists resources
added, removed, modified, and **Blocked** per Application. Each Application expands to one
compact field-level `dyff` for modifications. Added and removed resources show
their rendered YAML fields with `+` or `-` prefixes, including workload, storage,
service, and route configuration. Secret values, SealedSecret payloads, and runtime metadata are omitted. Redacted payload changes still count as changes.
No-change results are explicit. There are no visible commit IDs, separate base
comparison, or empty Application-configuration sections.

```mermaid
flowchart TD
    PR[Proposed Application and values] --> Plan[Affected-Application preflight]
    Plan -->|None| Noop[No cluster comparison needed]
    Plan -->|Affected| Render[Render complete proposed resources]
    Render --> Predict[Argo CD native dry-run: existing resources]
    Live[Affected live resources] --> Predict
    Predict --> Diff[Verified differences and explicit blockers]
    Render --> New[New resources: rendered additions]
    New --> Comment[Added / removed / modified / blocked]
    Diff --> Comment
```

Existing managed resources use Argo CD's native server-side dry-run comparison,
so API defaults are not shown as fields that would be removed. The complete
proposed chart and values are rendered locally first; the comparison does not
reuse the live chart version. Resource pruning is included in the prediction.
Removing an Application file **is** a deletion: the preview lists every resource
the Application manages as removed, and the lifecycle section below explains why.

The comment compares against the cluster as it exists when the preview runs.
That includes existing drift which syncing the proposed configuration would
correct. If Argo already applied the same desired state, the preview can report
no resource changes. It is not a guarantee about admission or controller behavior
after the observation.

The **Full diff** artifact contains redacted proposed resources, the
Application-definition comparison, resolved source versions, and full results.
Previous rendering is optional diagnosis when live prediction is blocked or
fails; it is not required for a successful live comparison. If that old render
is unavailable, a notice and proposed fields remain available. The comparison
covers every affected Application; comment size limits affect presentation only.
Artifacts are retained for seven days.

### Reading a partial or blocked preview

An immutable StatefulSet/PVC field, invalid resource, or admission-policy rejection
can block one existing resource while others compare successfully. The native
adapter isolates deterministic resource failures through serial batch splitting,
limited to eight extra isolation requests and a 180-second prediction budget.
Verified changes remain visible. Unverified resources appear in **Blocked** and
are excluded from the added/removed/modified counts; the check still fails.
When a budget expires, remaining resources are explicitly unverified rather than
silently marked unchanged.

A separate **Rendered intent — live prediction unavailable** section can show
what the old and proposed configuration render differently for a blocked resource.
It is a diagnostic comparison, not a validated Kubernetes result, and contributes
nothing to the verified counts. Use it to locate the intended field change before
planning a migration. A StatefulSet claim-template change may need a separate PVC
expansion or workload migration; CI performs neither.

Authentication, Kubernetes RBAC, transport, unknown server, and protocol errors
stop comparison instead of splitting every resource into more requests. Transient
HTTP/connection failures have bounded transport retries; isolation is not a retry
strategy for an unhealthy API. This keeps an API outage from becoming a request
storm.

Render/download/authentication errors, unsupported source options, invalid resource
objects, duplicate Application identities, unmapped deployment files, ownership
collisions, and an Application file without the resources finalizer produce failures.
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
whitelist: all Applications' lightweight resource inventories provide ownership
and known scopes, while full live manifests are fetched only for affected
Applications. All proposed renders register their CRDs before namespace
normalization. Missing kinds trigger API discovery and, if necessary, focused
live-CRD reads for the relevant API group rather than full downloads from every
CRD-owning Application. A chart can therefore introduce a new cluster-scoped or
namespaced custom resource, including a CRD provided by another affected
Application. Kubernetes API discovery supplies scope for kinds absent from that
evidence, such as transient hook Jobs. Unknown or conflicting scope fails the
preview instead of guessing a namespace.

Local rendering cannot certify all future admission/schema or controller effects.
Native prediction uses the existing Application's destination, project, and
comparison policy. A change to destination, project, ignoreDifferences, or the
Application's comparison-options annotation cannot be validated under the old
live policy and fails explicitly. Application settings changes are shown separately
so they do not disappear when workload manifests happen to match. Existing resources using Force/Replace are explicitly blocked because ordinary dry-run prediction cannot represent their replacement behavior.

New resources are **rendered additions**, not admission-checked predictions.
This also applies to every resource of a new Application. The preview does not
create these objects to test them; it cannot certify future schema/admission,
quota, hook, or controller effects. Ownership checks cover
resources visible in Argo CD's inventory; unmanaged cluster objects are outside
that inventory. Chart randomness can produce changes between renders, particularly
for generated credentials; secret values remain redacted.

## What happens after merge

```mermaid
flowchart TD
    PR[Pull request] --> Preview[ARC resource preview]
    Preview --> Comment[Added / removed / modified comment]
    PR --> Merge[Merge to main]
    Merge --> Root[Root Application argocd-apps]
    Root -->|add / update / prune| Apps[Child Applications]
    Merge --> Sources[Charts and values tracked by each Application]
    Apps --> Argo[Each Application auto-syncs]
    Sources --> Argo
    Argo --> Kubernetes[Kubernetes and operator controllers]
```

There is no GitHub deployment approval step. The required `preview` check is the
review gate: read the comment before merging, because the merge itself deploys.

| Change | Actual lifecycle after merge |
|---|---|
| Values/templates/manifests tracked by an existing Application | That Application detects the source change and syncs it (prune and self-heal on). Check its conditions and health. |
| Application file changes chart revision, sources, or destination | The root Application updates the live Application, which then syncs the new source. |
| New file under `argocd-apps/` | The root Application creates the Application, which then deploys its resources. |
| Removed file under `argocd-apps/` | The root Application prunes the Application. Its `resources-finalizer` then deletes **every resource it manages**, including PVCs, namespaces it created and CNPG databases. |
| Change to `bootstrap/argocd-apps.yaml` | Nothing syncs the root itself: apply it by hand with `kubectl apply -f bootstrap/argocd-apps.yaml`. |

Every file in `argocd-apps/` must carry the finalizer, or the preview fails:

```yaml
metadata:
  name: example
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
```

The root Application deliberately has no finalizer: deleting the root itself
(`kubectl delete application argocd-apps`) leaves every child Application and its
workloads running. It ignores live `metadata.finalizers` on its children
(`ignoreDifferences` with `RespectIgnoreDifferences=true`), because Argo CD adds
`pre-delete`/`post-delete` finalizers to Applications whose charts have
PreDelete/PostDelete hooks (Longhorn, node-feature-discovery). Without that, the
root reported them as drift and its sync stripped them, which would skip the
cleanup hooks on deletion.

The preview compares rendered intent against live state. It predicts resource
changes; Argo CD's sync result and the Application's health are what confirm them.

## Removing or renaming an Application

Removing a file deletes the Application and its resources, so the preview treats
it as destructive:

- The deleted Application is listed with every resource it manages as **removed**,
  and a notice explains the cascade.
- Data-bearing resources raise a **⚠️ Deletes data** banner: PersistentVolumeClaims,
  PersistentVolumes, Namespaces, CustomResourceDefinitions, StatefulSets and CNPG
  `Cluster`s. Claims another Application in the same PR keeps are not counted.
- A **rename** (one file removed, another added that renders the same resources)
  hands those resources over to the new Application instead of deleting them, with
  a notice. Data-bearing resources the new Application does not render are still
  flagged.

Before retiring an Application with state, take a backup or copy its data, then
merge the removal and watch the deletion finish:

```sh
kubectl -n argocd get application <name>          # gone once the finalizer completes
kubectl get all,pvc -n <namespace>                 # managed resources removed
```

To retire an Application but **keep** its workloads, remove the finalizer from the
live Application first (`kubectl -n argocd patch application <name> --type json
-p '[{"op":"remove","path":"/metadata/finalizers"}]'`), then merge the file
removal. The root prunes only the Application object, and the resources stay
behind unmanaged.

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
Argo CD. That trusted anchor is fetched lazily when needed; proposed resource
metadata cannot authorize the match.
`GITOPS_DISCOVERY=false` disables this optional discovery; a missing scope then
remains a failure if live inventory and CRD definitions cannot establish it.

Branch protection can require `preview` and the validation jobs, with an up-to-date
base branch at merge time. Cluster-backed preview credentials are restricted to
repository-owned branches; fork validation runs on GitHub-hosted runners.

## 🛠️ Troubleshoot preview failures

### A StatefulSet/PVC change is blocked

Read the named resource and error category, then inspect its separate rendered
intent. A claim-template resize can be rejected as an immutable StatefulSet spec
change even when the StorageClass supports PVC expansion. Verify the actual PVC,
StorageClass expansion setting, database/application backup, and workload owner
before choosing a migration. Do not delete a claim or recreate a StatefulSet
merely to make the preview green. The check reports this limitation and executes
no expansion, replacement, or data migration.

A generic old `gRPC status 2` is not enough to diagnose the cause. Current output
separates immutable-field/schema/admission blockers from API/RBAC failures without
publishing raw error text that could contain resource values.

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
`argocd-server-native-diff-rbac` role and binding through `charts/argocd`.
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
