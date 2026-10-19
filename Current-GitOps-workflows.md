# GitOps pipeline before PR #265

This historical page records the delivery implementation at
[`19749ec`](https://github.com/harish2k01/homelab-ops/tree/19749ec9dc732540962bacc686be0d6e12bdef94),
the accepted repository configuration when this wiki was assembled on 19 October
2026. PR #265 has since merged; [GitOps workflows](GitOps-workflows) documents the replacement and its current approval behavior.

## Pull-request preview

`GitOps PR Preview` runs on repository-owned PRs opened, synchronized, reopened,
or marked ready for review. Its `preview` job uses `homelab-ops-runner`. It reads
changed paths under `argocd-apps`, `charts`, `infra`, and `manifests`, maps them to
Applications, and maintains a `friday-pa` PR comment.

Trusted workflow scripts come from the base revision; the proposal is checked
out separately. Existing Applications are compared using `argocd app diff`, with
this repository's sources overridden to the PR revision. New Applications are
rendered locally. Rendered output is retained for seven days. Python, Helm,
Argo CD, and dyff are installed as needed.

The distinction matters for chart-version changes: an existing live Application
still supplies its chart configuration to `argocd app diff`. Overriding the Git
values revision does not replace the live chart version with a proposed version.
The prepared replacement renders the complete proposed Application instead.

Render failures can appear in the comment while the old preview job remains
successful. Both preview and apply also have a default 30-Application limit.
Those behaviors are corrected in the prepared implementation.

## Post-merge Application apply

`GitOps PR Apply` is triggered when a repository-owned PR touching
`argocd-apps/**` is merged. A request job identifies affected Applications and
posts a deployment comment. The `deploy` job uses the `olympus` environment,
whose required-reviewer protection holds it for approval. That environment also
contains the deployment-specific Argo CD token.

After approval, the job applies the merged Application definitions, requests sync,
and waits for synced and healthy state. Source revisions remain as declared,
including `targetRevision: main`. Deleted Applications are reported for manual
cleanup. A single failure stops this sequential apply script; reporting runs
separately on a GitHub-hosted runner.

This approval controls that workflow's writes. Existing Argo CD automated sync
can independently reconcile accepted branch changes. Chart/values-only PRs and
direct version-update commits do not enter this PR apply trigger.

## Image-version updater

The reusable `Update App Version` workflow accepts an Application name, published
image tag, optional SHA-256 digest, and optional runner label. The default runner
is `homelab-ops-runner`. It updates the matching values file and local
`Chart.yaml` appVersion where present, and commits changed deployment values to
`main` using the caller's GitHub App. Identical image identities are a no-op.

The updater validates names, tags, and digests before passing them to yq as data.
Its Node test workflow runs for changes to updater scripts and workflows.

## Prepared replacement

The [workflow update](GitOps-workflows) uses one planner for preview and
reconciliation, renders base/proposed/live states separately, fails incomplete
previews, and reports per-Application outcomes. Main pushes enter serialized,
cumulative reconciliation; the image updater remains an intentional trusted
release path. Application deletion decisions and dependencies are explicit.

The `olympus` environment retains its secret scope during migration. Automatic
merge-authorized execution becomes active when its reviewer gate is removed;
publishing this wiki alone does not change that setting or deploy a workload.

## Source references

- [Preview workflow at the documented revision](https://github.com/harish2k01/homelab-ops/blob/19749ec9dc732540962bacc686be0d6e12bdef94/.github/workflows/gitops-pr-preview.yaml)
- [Apply workflow at the documented revision](https://github.com/harish2k01/homelab-ops/blob/19749ec9dc732540962bacc686be0d6e12bdef94/.github/workflows/gitops-pr-apply.yaml)
- [Version updater at the documented revision](https://github.com/harish2k01/homelab-ops/blob/19749ec9dc732540962bacc686be0d6e12bdef94/.github/workflows/update-version.yaml)
