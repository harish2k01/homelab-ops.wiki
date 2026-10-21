# 🔧 Operations handbook

Start with the smallest failing boundary. Keep the first useful error and its
timestamp before retrying anything; restarting a pod can erase the previous
container's evidence while leaving the underlying route, volume, or credential
problem unchanged.

## Choose an investigation

| What you observe | Question to answer | Chapter |
|---|---|---|
| One URL fails | Does the request reach the correct origin and backend? | [Networking](Networking-and-access) |
| Many URLs fail together | Is DNS, the tunnel origin, gateway, or shared storage failing? | [Architecture](Architecture), then [Networking](Networking-and-access) |
| Pod Pending or ContainerCreating | Scheduling, image pull, claim binding, or mount? | [Storage](Storage-and-databases) and the application guide |
| Pod Running but not Ready | Which readiness check fails, and is its dependency available? | [Troubleshooting](Troubleshooting) |
| App loses data after a restart | Was the right claim mounted at the application's actual data path? | [Storage](Storage-and-databases) |
| Healthy pods but database errors | Is the writable database endpoint ready, and does the application use the matching database/credential reference? | [Database checks](Storage-and-databases) |
| GitOps is Synced but behavior is wrong | Is the failure outside declarative convergence: UI state, external API, data, or request routing? | The [service guide](Application-guides) |
| PR preview stays queued or fails | Is the runner available, and can the read-only preview reach Argo CD? | [CI and runners](CI-and-runners), [GitOps workflows](GitOps-workflows) |
| Prometheus works but logs disappear | Is Alloy collecting, and is Loki accepting writes? | [Observability](Observability) |

## Capture enough context to follow the failure

For example, if Ghost fails, start in its namespace rather than dumping the entire
cluster. Replace the application only after identifying its actual namespace in
the [application guides](Application-guides).

```sh
kubectl config current-context
kubectl -n ghost get pods,services,pvc -o wide
kubectl -n ghost get events --sort-by=.lastTimestamp
kubectl -n argocd get application ghost
```

The expected context is `admin@olympus`. A Pending pod needs its scheduling/mount
events; a crashing pod needs current and previous logs from the failing container;
an empty Service endpoint set needs selector/readiness checks. If these objects
look healthy, follow Ghost's [request and dependency path](Application-ghost)
rather than treating Argo's Synced state as a complete functional test.

## Before a recovery action

Identify the state being protected: a database, application configuration claim,
NFS dataset, Sealed Secrets key, or external configuration. Check whether a usable
backup exists and what that backup includes. The current Longhorn backup target
and CNPG backup configuration have documented gaps; two replicas are not a restore
history. Read [Storage and databases](Storage-and-databases) before deleting claims
or replacing database instances.

For a declarative configuration correction, change the owning repository and
inspect the preview. A temporary live change can be reverted by Argo self-heal.
For application UI/database state, a Helm values edit may have no effect at all.
The service guides explain the relevant owner and the recovery prerequisites.

Continue with [Troubleshooting](Troubleshooting) for detailed cross-platform
procedures, or [Application guides](Application-guides) for a single service.
