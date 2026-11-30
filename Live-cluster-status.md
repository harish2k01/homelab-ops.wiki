# 🗃️ Historical cluster audit — 19 October 2026

> **Changed since this snapshot (checked 1 December 2026):**
> - Nodes run Talos v1.14.7 and Kubernetes v1.37.3.
> - Argo CD has 66 Applications: the root `argocd-apps` plus 65 children, all Synced and Healthy. Merging to `main` deploys; see [GitOps workflows](GitOps-workflows).
> - Removed Application files: external-secrets-operator, hashicorp-vault, ingress-nginx, jellyfin (runs as an LXC on Proxmox), grafana-dashboards, portfolio-dev, portfolio-tracker. Added since: adguardhome-sync, metrics-server, olympus, profilarr, railwatch, vector, verdaccio, zot, media.
> - PaperVault and its database are no longer in the cluster. CNPG now runs five Clusters; see [Storage and databases](Storage-and-databases).

This page is an archived observation, not the current deployment design. On
21 October 2026 the main-push `GitOps Reconcile` workflow was disabled; the
repository is moving to [preview-only GitHub Actions](GitOps-workflows). The
approval, deployment-account, and pending-PR findings below describe the older
implementation and are not activation instructions. Refresh Kubernetes state
with the service runbooks before using a dated status during an incident.

## 🛰️ Snapshot — 19 October 2026

This audit read Kubernetes context `admin@olympus` on 19 October 2026, with
resource snapshots and monitoring API checks collected around **17:10–17:20 IST**.
It records the state observed at that time; Git and cluster state can change
independently afterward. No Application was synced, no workload restarted, and no
Secret payload or key material retrieved as part of this audit.

| Scope | Observation |
| --- | --- |
| Argo CD Applications | **58 observed; all 58 Synced** |
| Application health | **57 Healthy; Alloy Progressing** |
| Active Prometheus targets | **47 up; zero down** |
| Sealed Secrets | Controller 1/1 ready; all 19 SealedSecrets Synced=True |
| ARC | Controller 1/1 ready; eight AutoscalingRunnerSets in Running phase |
| Argo CD version | `v3.4.6`; application controller, server, repo server, ApplicationSet and notification controllers ready |
| Grafana | `13.1.1`; health API database=ok |
| Loki | 1/1 ready; HTTP readiness endpoint returns ready |

The maintainer describes declared applications as in use, except External Secrets
Operator and HashiCorp Vault. That operational intent is retained in the
[Application catalog](Application-catalog). The live Argo CD inventory is a
separate observation: **64 Applications are declared in the repository, while 58
were present in this cluster**.

## Declared Applications absent from the observed Argo CD inventory

| Application | Interpretation |
| --- | --- |
| `external-secrets-operator` | Configured but unused by maintainer intent; no matching namespace/controller or ExternalSecret/store objects observed |
| `hashicorp-vault` | Configured but unused by maintainer intent; no matching namespace/server workload observed |
| `grafana-dashboards` | Declared Application absent; this alone does not establish the presence or absence of individual dashboard ConfigMaps |
| `ingress-nginx` | Declared Application absent; inspect actual routes and ingress controllers before inferring the request path |
| `jellyfin` | Declared Application absent; user intent remains in-use, so confirm how its workload is currently managed |
| `portfolio-tracker` | Declared Application absent; user intent remains in-use, so confirm its deployed owner and location |

An absent Argo CD Application does not establish that the associated service is
unavailable. It can be managed elsewhere, use another name, or have resources
remaining in the cluster. Under the current preview-only design, Actions does
not create any of these Applications; intentional registration belongs to their
Argo-managed parent/ApplicationSet or an operator.

## ⚠️ Findings that need follow-up

### Alloy is persistently unready on apollo

The `alloy` DaemonSet was 2/3 ready. Pod `monitoring/alloy-sjkzn` on `apollo`
repeatedly timed out on its readiness endpoint
`http://10.244.0.157:12345/-/ready`. The warning series began 18 October at
01:52 IST and had 15,056 occurrences by 19 October at 17:11 IST.

A narrow log sample showed Kubernetes log-tail request deadlines and client-side
API throttling. The Alloy container has a 250m CPU limit and was observed using
250m. Its live configuration performs cluster-wide Kubernetes pod discovery from
three DaemonSet replicas without a node-name filter or pipeline clustering to
partition targets. Debug logging is enabled. These are concrete investigation
points, not a proven single cause.

Prometheus was firing `KubePodNotReady` and `KubeDaemonSetRolloutStuck` for Alloy,
and informational `CPUThrottlingHigh` alerts for Alloy and Ghost. `Watchdog` and
Ghost's `InfoInhibitor` were also present. All configured scrape targets were up,
so scrape success should not be confused with complete log collection or healthy
application resources. See [Observability](Observability) for checks and next
investigation steps.

### Retired workflow authorization failure (historical)

The initial new workflow run
[39219269574](https://github.com/harish2k01/homelab-ops/actions/runs/39219269574)
stopped before applying an Application definition because the deployed
`gitops-pr-deployer` account could not read project `default`. Live Application
permissions existed for `default/*`, but the required scoped
`projects, get, default` permission was absent. Pending
[PR #266](https://github.com/harish2k01/homelab-ops/pull/266) addresses that
permission and plans changes before requesting the deployment environment, so a
no-op does not unnecessarily wait for approval.

The GitHub `olympus` required-reviewer gate remained enabled during this audit.
Merge, workflow success, environment authorization, Argo CD policy convergence,
and workload convergence are separate events. This workflow is now retired; refer to
[GitOps workflows](GitOps-workflows) for the current preview-only process and
[Secrets and identity](Secrets-and-identity) for the observed account boundary.

### Historical exporter warnings are not a current outage

The SMART exporter had earlier readiness timeout events, including an event
series last updated on 19 October at 16:19 IST. Its DaemonSet was 2/2 ready in the
audit, and all active Prometheus targets were up. Keep this history available for
correlation; do not describe those two pods as currently unhealthy solely because
warnings remain in the event list.

## Observed Application revisions

These are controller-reported status values, without forcing an Argo CD refresh.
Multi-source revision lists preserve source order. Git hashes below are shortened
to 12 characters for readability; use the command below for complete values.
A Synced state refers to the controller's current desired-state comparison and
does not prove every source revision matches a newer repository commit.

| Application | Namespace | Sync | Health | Observed source revisions |
| --- | --- | --- | --- | --- |
| `adguard-home` | `adguard-home` | Synced | Healthy | `0.1.2`, `fbda99db01ac`, `fbda99db01ac` |
| `alloy` | `monitoring` | Synced | Progressing | `1.11.0`, `fbda99db01ac` |
| `argocd` | `argocd` | Synced | Healthy | `10.2.2`, `fbda99db01ac`, `fbda99db01ac` |
| `bazarr` | `media` | Synced | Healthy | `0.1.2`, `fbda99db01ac` |
| `bazarr4k` | `media` | Synced | Healthy | `0.1.2`, `fbda99db01ac` |
| `bentopdf` | `bentopdf` | Synced | Healthy | `0.1.3`, `fbda99db01ac` |
| `cert-manager` | `cert-manager` | Synced | Healthy | `v1.21.1`, `fbda99db01ac`, `fbda99db01ac` |
| `cloudflared` | `cloudflare` | Synced | Healthy | `0.1.1`, `fbda99db01ac` |
| `cloudnative-pg` | `cloudnative-pg` | Synced | Healthy | `0.29.0`, `fbda99db01ac` |
| `csi-driver-nfs` | `kube-system` | Synced | Healthy | `4.13.4`, `fbda99db01ac` |
| `firefly-iii` | `firefly-iii` | Synced | Healthy | `0.1.3`, `fbda99db01ac`, `fbda99db01ac` |
| `flaresolverr` | `media` | Synced | Healthy | `0.1.2`, `fbda99db01ac` |
| `gateway-api` | `default` | Synced | Healthy | `fbda99db01ac` |
| `gh-runner-scale-set-controller` | `arc-systems` | Synced | Healthy | `sha256:3e045dbf4552576b6163e594fa73fd9b7dfe0d949eb19c940cce9b555c5cacb8`, `fbda99db01ac`, `fbda99db01ac` |
| `ghost` | `ghost` | Synced | Healthy | `0.2.3`, `fbda99db01ac`, `fbda99db01ac` |
| `headlamp` | `headlamp` | Synced | Healthy | `0.44.0`, `4f60025a7f9d`, `4f60025a7f9d` |
| `helm-charts-gh-runner-scale-set` | `arc-systems` | Synced | Healthy | `sha256:12cf327bba7c865d369524c06f63b26e1c5b876446a1c4f7c7c462f3d44ffb2a`, `fbda99db01ac` |
| `homelab-ops-gh-runner-scale-set` | `arc-systems` | Synced | Healthy | `sha256:12cf327bba7c865d369524c06f63b26e1c5b876446a1c4f7c7c462f3d44ffb2a`, `fbda99db01ac` |
| `homepage` | `homepage` | Synced | Healthy | `0.1.0`, `fbda99db01ac` |
| `immich` | `immich` | Synced | Healthy | `sha256:b8e890d0d9804759c6b6f3e5f9a850512ca09b9ccc6d137a2f85cbf761981bd1`, `fbda99db01ac`, `fbda99db01ac` |
| `infra` | `argocd` | Synced | Healthy | `fbda99db01ac` |
| `kube-prometheus-stack` | `monitoring` | Synced | Healthy | `88.0.1`, `fbda99db01ac`, `fbda99db01ac` |
| `loki` | `monitoring` | Synced | Healthy | `18.7.1`, `fbda99db01ac` |
| `longhorn` | `longhorn-system` | Synced | Healthy | `1.11.1`, `fbda99db01ac`, `fbda99db01ac` |
| `metallb` | `metallb-system` | Synced | Healthy | `0.16.1`, `fbda99db01ac`, `fbda99db01ac` |
| `node-feature-discovery` | `monitoring` | Synced | Healthy | `0.19.0`, `fbda99db01ac` |
| `papervault-gh-runner-scale-set` | `arc-systems` | Synced | Healthy | `sha256:12cf327bba7c865d369524c06f63b26e1c5b876446a1c4f7c7c462f3d44ffb2a`, `fbda99db01ac` |
| `portfolio-dev` | `portfolio` | Synced | Healthy | `fbda99db01ac` |
| `portfolio-gh-runner-scale-set` | `arc-systems` | Synced | Healthy | `sha256:12cf327bba7c865d369524c06f63b26e1c5b876446a1c4f7c7c462f3d44ffb2a`, `fbda99db01ac` |
| `portfolio-next` | `portfolio` | Synced | Healthy | `0.1.0`, `fbda99db01ac` |
| `portfolio-next-gh-runner-scale-set` | `arc-systems` | Synced | Healthy | `sha256:12cf327bba7c865d369524c06f63b26e1c5b876446a1c4f7c7c462f3d44ffb2a`, `fbda99db01ac` |
| `portfolio-prod` | `portfolio` | Synced | Healthy | `fbda99db01ac` |
| `portfolio-tracker-gh-runner-scale-set` | `arc-systems` | Synced | Healthy | `sha256:12cf327bba7c865d369524c06f63b26e1c5b876446a1c4f7c7c462f3d44ffb2a`, `fbda99db01ac` |
| `prowlarr` | `media` | Synced | Healthy | `0.1.2`, `fbda99db01ac` |
| `pve-exporter` | `monitoring` | Synced | Healthy | `0.1.0`, `fbda99db01ac`, `fbda99db01ac` |
| `qbittorrent` | `media` | Synced | Healthy | `0.1.2`, `fbda99db01ac` |
| `qbittorrent-exporter` | `monitoring` | Synced | Healthy | `0.1.0`, `fbda99db01ac`, `fbda99db01ac` |
| `radarr` | `media` | Synced | Healthy | `0.1.2`, `fbda99db01ac` |
| `radarr4k` | `media` | Synced | Healthy | `0.1.2`, `fbda99db01ac` |
| `railwatch-gh-runner-scale-set` | `arc-systems` | Synced | Healthy | `sha256:12cf327bba7c865d369524c06f63b26e1c5b876446a1c4f7c7c462f3d44ffb2a`, `fbda99db01ac` |
| `renovate` | `renovate` | Synced | Healthy | `46.138.0`, `fbda99db01ac`, `fbda99db01ac` |
| `robusta` | `monitoring` | Synced | Healthy | `0.37.0`, `fbda99db01ac` |
| `scrutiny` | `monitoring` | Synced | Healthy | `0.2.2`, `fbda99db01ac` |
| `sealed-secrets` | `kube-system` | Synced | Healthy | `2.19.1`, `fbda99db01ac` |
| `seerr` | `media` | Synced | Healthy | `0.1.2`, `fbda99db01ac` |
| `smartctl-exporter` | `monitoring` | Synced | Healthy | `fbda99db01ac`, `fbda99db01ac` |
| `sonarqube` | `sonarqube` | Synced | Healthy | `2026.4.0`, `fbda99db01ac`, `fbda99db01ac` |
| `sonarr` | `media` | Synced | Healthy | `0.1.2`, `fbda99db01ac` |
| `sonarranime` | `media` | Synced | Healthy | `0.1.2`, `fbda99db01ac` |
| `speedtest-tracker` | `monitoring` | Synced | Healthy | `0.1.3`, `fbda99db01ac`, `fbda99db01ac` |
| `syncthing` | `syncthing` | Synced | Healthy | `0.1.0`, `fbda99db01ac`, `fbda99db01ac` |
| `tailscale` | `tailscale` | Synced | Healthy | `0.1.1`, `fbda99db01ac`, `fbda99db01ac` |
| `tech-bytes-playground-gh-runner-scale-set` | `arc-systems` | Synced | Healthy | `sha256:12cf327bba7c865d369524c06f63b26e1c5b876446a1c4f7c7c462f3d44ffb2a`, `fbda99db01ac` |
| `tor-proxy` | `media` | Synced | Healthy | `0.1.2`, `fbda99db01ac` |
| `traefik` | `traefik` | Synced | Healthy | `41.1.0`, `fbda99db01ac`, `fbda99db01ac` |
| `umami` | `umami` | Synced | Healthy | `0.1.0`, `fbda99db01ac`, `fbda99db01ac` |
| `uptime-kuma` | `monitoring` | Synced | Healthy | `0.1.2`, `fbda99db01ac`, `fbda99db01ac` |
| `vaultwarden` | `vaultwarden` | Synced | Healthy | `0.1.1`, `fbda99db01ac`, `fbda99db01ac` |

## 🔎 Reproduce the read-only checks

```sh
kubectl config current-context
kubectl -n argocd get applications.argoproj.io
kubectl -n argocd get applications.argoproj.io -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.sync.revisions}{"\n"}{end}'
kubectl -n monitoring get deployment,statefulset,daemonset
kubectl -n monitoring get prometheus,alertmanager
kubectl -n arc-systems get autoscalingrunnersets.actions.github.com
kubectl -n kube-system get deployment sealed-secrets-controller
kubectl get sealedsecrets.bitnami.com -A
kubectl get externalsecrets.external-secrets.io,secretstores.external-secrets.io -A
kubectl get clustersecretstores.external-secrets.io
kubectl get --raw /api/v1/namespaces/monitoring/services/http:kube-prometheus-stack-prometheus:9090/proxy/api/v1/targets
kubectl get --raw /api/v1/namespaces/monitoring/services/http:kube-prometheus-stack-grafana:80/proxy/api/health
kubectl get --raw /api/v1/namespaces/monitoring/services/http:loki:3100/proxy/ready
```

The monitoring HTTP checks use the Kubernetes API proxy and require corresponding
Kubernetes authorization. They verify internal endpoints through that route; they
do not test the public Cloudflare path or a user's browser session.

Related reference pages: [Live network reference](Live-network-reference),
[Live storage reference](Live-storage-reference), [CI and runners](CI-and-runners),
[Observability](Observability), and [Secrets and identity](Secrets-and-identity).
