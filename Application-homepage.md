# 🏠 Homepage

Homepage is the service landing page at **https://skynet.k8s.harish2k01.xyz**. Traefik routes to `homepage/homepage:3000`. Its Kubernetes integration has RBAC for Gateway API discovery and metrics.

The important local choice is **homepage.config.enabled: false**: the chart does not supply the complete dashboard configuration. A **128 MiB Longhorn** volume mounted at **/app/config** keeps the application configuration; its `images` subdirectory is also mounted at `/app/public/images`. These persisted files explain why restoring Helm values alone may not restore tiles, widgets, or custom artwork.

## When the dashboard rejects a hostname

```sh
kubectl -n homepage logs deployment/homepage --tail=100
kubectl -n homepage describe httproute homepage
curl -I --resolve skynet.k8s.harish2k01.xyz:443:10.10.10.252 https://skynet.k8s.harish2k01.xyz/
```

The allowed host is `skynet.k8s.harish2k01.xyz`. An IP URL or different hostname can fail the application's host validation even with a healthy pod. Use the correct hostname rather than weakening validation during diagnosis.

## When tiles or widgets disappear

```sh
kubectl -n homepage get deployment homepage
kubectl -n homepage get pvc
kubectl -n homepage describe deployment homepage
kubectl -n homepage logs deployment/homepage --tail=100
```

Confirm the config claim is bound/mounted and inspect parse errors. A widget failure can be its target app's API or credentials, even when Homepage is healthy. Kubernetes discovery failures should be checked against its service-account RBAC and route annotations.

Before rebuilding or migrating, preserve the configuration directory and images with the established backup procedure; do not assume Argo can regenerate them. Keep widget secrets out of the wiki. If the claim is unavailable, follow [Longhorn](Application-longhorn) rather than generating a new empty configuration.

Sources: [values and route settings](https://github.com/harish2k01/homelab-ops/blob/main/charts/homepage/values.yaml).
