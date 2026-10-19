# gateway-api

Installs the Gateway API resource definitions consumed by the Traefik Gateway and HTTPRoutes.

**Use:** In use.  
**Namespace:** `default`. **Argo CD project:** `default`.

Application definition: [argocd-apps/gateway-api.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/gateway-api.yaml).

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://github.com/harish2k01/homelab-ops | `path=charts/gateway-api` | `main` | `gateway-api` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **false**; self-healing: **true**.
- Sync options: `ServerSideApply=true`.

Ignored-difference rules are declared for:
- apiextensions.k8s.io/CustomResourceDefinition all matching resources; paths: /spec/conversion, /status

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

This Application deploys repository manifests directly; it has no separate Helm values file.

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| CustomResourceDefinition | `backendtlspolicies.gateway.networking.k8s.io` | Additional Kubernetes configuration supplied alongside the chart. | [charts/gateway-api/standard-install.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/gateway-api/standard-install.yaml) |
| CustomResourceDefinition | `gatewayclasses.gateway.networking.k8s.io` | Additional Kubernetes configuration supplied alongside the chart. | [charts/gateway-api/standard-install.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/gateway-api/standard-install.yaml) |
| CustomResourceDefinition | `gateways.gateway.networking.k8s.io` | Additional Kubernetes configuration supplied alongside the chart. | [charts/gateway-api/standard-install.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/gateway-api/standard-install.yaml) |
| CustomResourceDefinition | `grpcroutes.gateway.networking.k8s.io` | Additional Kubernetes configuration supplied alongside the chart. | [charts/gateway-api/standard-install.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/gateway-api/standard-install.yaml) |
| CustomResourceDefinition | `httproutes.gateway.networking.k8s.io` | Additional Kubernetes configuration supplied alongside the chart. | [charts/gateway-api/standard-install.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/gateway-api/standard-install.yaml) |
| CustomResourceDefinition | `listenersets.gateway.networking.k8s.io` | Additional Kubernetes configuration supplied alongside the chart. | [charts/gateway-api/standard-install.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/gateway-api/standard-install.yaml) |
| CustomResourceDefinition | `referencegrants.gateway.networking.k8s.io` | Additional Kubernetes configuration supplied alongside the chart. | [charts/gateway-api/standard-install.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/gateway-api/standard-install.yaml) |
| CustomResourceDefinition | `tlsroutes.gateway.networking.k8s.io` | Additional Kubernetes configuration supplied alongside the chart. | [charts/gateway-api/standard-install.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/gateway-api/standard-install.yaml) |
| ValidatingAdmissionPolicy | `safe-upgrades.gateway.networking.k8s.io` | Additional Kubernetes configuration supplied alongside the chart. | [charts/gateway-api/standard-install.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/gateway-api/standard-install.yaml) |
| ValidatingAdmissionPolicyBinding | `safe-upgrades.gateway.networking.k8s.io` | Additional Kubernetes configuration supplied alongside the chart. | [charts/gateway-api/standard-install.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/gateway-api/standard-install.yaml) |

## Operations

```sh
argocd app get gateway-api
argocd app diff gateway-api
kubectl -n default get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
