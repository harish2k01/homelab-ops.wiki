# vaultwarden

Self-hosted password-management server with persistent state, route configuration, and referenced credentials.

**Use:** In use.  
**Namespace:** `vaultwarden`. **Argo CD project:** `default`.

Application definition: [argocd-apps/vaultwarden.yaml](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/vaultwarden.yaml).

## Persistent state and exposure

The supplied values enable a 128 Mi Longhorn configuration claim and an HTTPRoute.
The Application and its supporting secret/configuration sources describe server
deployment; user vault contents and encryption material are private application
data. The UI route, persistent state, and referenced credentials are separate
dependencies when diagnosing availability or restoring the workload.

## Sources and rendering

| Position | Repository | Chart/path/ref | Revision | Release |
|---|---|---|---|---|
| 1 | https://harish2k01.github.io/helm-charts | `chart=vaultwarden` | `0.1.1` | `vaultwarden` |
| 2 | https://github.com/harish2k01/homelab-ops | `ref=values` | `main` | `vaultwarden` |
| 3 | https://github.com/harish2k01/homelab-ops | `path=manifests/vaultwarden` | `main` | `vaultwarden` |

The repository values and supporting sources are combined by Argo CD. A values-only ref does not deploy resources by itself. Source order remains significant for multi-source Applications.

## Synchronization

- Automated sync: **configured**.
- Pruning: **true**; self-healing: **true**.
- Sync options: `CreateNamespace=true`.

## Configuration in this repository

These are values supplied by the repository, not a claim that every value differs from the upstream default. Unspecified settings inherit the pinned chart defaults. Credential material and identifying infrastructure values are omitted.

### charts/vaultwarden/values.yaml

[charts/vaultwarden/values.yaml](https://github.com/harish2k01/homelab-ops/blob/main/charts/vaultwarden/values.yaml)

<details>
<summary>Runtime, service, persistence, scheduling, and integration settings</summary>

| Setting | Declared value |
|---|---|
| `podSecurityContext.fsGroup` | `1000` |
| `env.TZ` | `Asia/Kolkata` |
| `env.DOMAIN` | `https://vaultwarden.k8s.harish2k01.xyz` |
| `env.SIGNUPS_ALLOWED` | `false` |
| `env.SMTP_HOST` | `smtp.mail.me.com` |
| `env.SMTP_FROM` | `[contact/account identifier omitted]` |
| `env.SMTP_FROM_NAME` | `Vaultwarden` |
| `env.SMTP_SECURITY` | `starttls` |
| `env.SMTP_PORT` | `587` |
| `secretEnv.existingSecret.name` | `vaultwarden-secret` |
| `secretEnv.existingSecret.keys[0].envName` | `SMTP_USERNAME` |
| `secretEnv.existingSecret.keys[0].secretKey` | `SMTP_USERNAME` |
| `secretEnv.existingSecret.keys[0].optional` | `True` |
| `secretEnv.existingSecret.keys[1].envName` | `SMTP_PASSWORD` |
| `secretEnv.existingSecret.keys[1].secretKey` | `SMTP_PASSWORD` |
| `secretEnv.existingSecret.keys[1].optional` | `True` |
| `persistence.config.enabled` | `True` |
| `persistence.config.size` | `128Mi` |
| `persistence.config.storageClassName` | `longhorn` |
| `httpRoute.enabled` | `True` |
| `httpRoute.parentRefs[0].name` | `traefik-gateway` |
| `httpRoute.parentRefs[0].namespace` | `traefik` |
| `httpRoute.parentRefs[0].sectionName` | `websecure` |
| `httpRoute.hostnames[0]` | `vaultwarden.k8s.harish2k01.xyz` |

</details>

## Disabled or unspecified features

No explicit false `.enabled` switches were found in the supplied values. This does not establish the state of settings absent from those values.

<details><summary>Relevant fields with no repository override</summary>

- `resources`

</details>

An empty field is an unspecified override, not proof that the upstream feature is disabled.

## Supporting resources and integrations

| Kind | Name | Function | Source |
|---|---|---|---|
| SealedSecret | `vaultwarden-secret` | Encrypted credential delivery; payload omitted. | [manifests/vaultwarden/vaultwarden-secret.yaml](https://github.com/harish2k01/homelab-ops/blob/main/manifests/vaultwarden/vaultwarden-secret.yaml) |

## Operations

```sh
argocd app get vaultwarden
argocd app diff vaultwarden
kubectl -n vaultwarden get pods,services,pvc
```

Argo CD sync status describes configuration convergence; Kubernetes health and application behavior provide separate signals. Resource names, service ports, persistence, and enabled monitoring hooks are shown above. External application state—such as UI-created users, indexer accounts, monitors, and peer relationships—is not defined by chart installation alone.

Related references: [Architecture](Architecture), [Networking](Networking-and-access), [Storage](Storage-and-databases), [Monitoring](Observability), [Secrets](Secrets-and-identity), and [Troubleshooting](Troubleshooting).
