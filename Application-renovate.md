# 🤖 Renovate dependency updates

Renovate runs as a Kubernetes CronJob **renovate/renovate** every six hours, **0 */6 * * *** in **Asia/Kolkata**. It scans **harish2k01/helm-charts** and **harish2k01/homelab-ops** and opens dependency PRs; it does not deploy the cluster itself.

The job creates a short-lived GitHub App installation token from credential-backed environment values before Renovate runs. Repository Renovate configuration controls update matching/grouping, while the GitOps preview/reconcile workflows handle review/deployment.

## When expected update PRs are absent

```sh
kubectl -n renovate get cronjob renovate
kubectl -n renovate describe cronjob renovate
kubectl -n renovate get jobs --sort-by=.metadata.creationTimestamp
kubectl -n renovate get pods
```

Check suspend state, last schedule, failed jobs, and whether a job actually ran after the release was published. Read the relevant job's logs locally, checking GitHub authentication/API errors, dependency extraction, and repository configuration. Logs may contain sensitive authentication context; do not paste them into the wiki wholesale.

A completed pod only proves the process exited successfully; Renovate may intentionally leave a dependency pending because of schedules, release-age rules, ignored versions, or registry metadata.

## When a Renovate PR is green but has no useful diff

Check the exact chart/image revision being rendered and the PR's changed values. Preview needs the proposed Application/chart configuration, not just the live Application's current chart. See [GitOps workflows](GitOps-workflows) for how this was addressed.

For auth failures, confirm the GitHub App installation and repository permissions and Secret references. Do not work around a broken App installation with a personal administrator token. Before manually launching another scan, check for an already running job to avoid duplicate API load.

Sources: [job values](https://github.com/harish2k01/homelab-ops/blob/main/charts/renovate/values.yaml), [supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/renovate).
