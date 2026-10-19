# 🔗 Tailscale subnet routers

Two StatefulSet pods, **tailscale/tailscale-0** and **tailscale-1**, advertise **10.10.10.0/24** to the tailnet. These are subnet-router pods, **not the Tailscale Kubernetes operator**. Exit-node mode is disabled; clients should not route all Internet traffic through this cluster.

Each router persists state on a **128 MiB Longhorn** volume. `authOnce: true` avoids fresh authentication on every restart, `acceptDns: false` preserves the pod's cluster DNS, and firewall mode is automatic. Authentication uses Secret **tailscale-auth-secret**, key **TS_AUTHKEY**.

## When remote clients cannot reach internal services

```sh
kubectl -n tailscale get statefulset tailscale
kubectl -n tailscale get pods -o wide
kubectl -n tailscale get pvc
kubectl -n tailscale logs tailscale-0 --tail=100
kubectl -n tailscale logs tailscale-1 --tail=100
kubectl -n tailscale exec tailscale-0 -- tailscale status
```

Distinguish router connectivity from route approval and client route acceptance in Tailscale. If the tailnet connects but `10.10.10.252` is unreachable, inspect subnet-route policy and LAN forwarding. If IP connectivity works but `*.k8s.harish2k01.xyz` does not resolve, investigate the remote client's DNS configuration, not Traefik first.

## When the second router remains Pending

The topology spread rule balances matching pods across eligible **topology.kubernetes.io/zone** domains with `maxSkew: 1` and `DoNotSchedule`. It does not set `minDomains`, so one eligible zone can still host both replicas. Check zone labels, node eligibility, and the actual FailedScheduling event rather than assuming two separate zones are mandatory.

```sh
kubectl get nodes -L topology.kubernetes.io/zone
kubectl -n tailscale describe pod tailscale-1
```

Firewall table errors require checking the nftables/legacy selection and node network support. Before changing persisted state or rotating auth, confirm the failure is actually authentication; deleting a router claim can discard device identity and require reapproval.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/tailscale/values.yaml), [supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/tailscale).
