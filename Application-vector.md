# 🪵 Vector — Talos node logs

Vector collects the logs that Talos itself produces: machined, kubelet, etcd, containerd, apid and the other system services, plus kernel messages. These never appear as pod logs, so [Alloy](Application-alloy) cannot see them. Vector forwards them to [Loki](Application-loki), next to the pod logs.

It runs in `monitoring` as a DaemonSet from the upstream `vector` chart in Agent role, on every node including the control plane, with host networking.

```mermaid
flowchart LR
  M[Talos machined: service logs] -->|tcp 127.0.0.1:6050| V[Vector on the same node]
  K[Talos kernel log] -->|tcp 127.0.0.1:6051| V
  V -->|labels job, node, service| L[Loki]
```

Each node's Talos machine config sets `machine.logging.destinations` to `tcp://127.0.0.1:6050/` and a `KmsgLogConfig` to `tcp://127.0.0.1:6051/`. Those patches live in the separate `olympus-talos-k8s-cluster` repository. Vector labels every line `job="talos"` with the node name and Talos service.

Query examples in Grafana's Explore view (Loki data source):

```logql
{job="talos", node="zeus", service="etcd"}
{job="talos", service="kernel"} |= "error"
```

## When node logs stop arriving

```sh
kubectl -n monitoring get ds vector
kubectl -n monitoring get pods -l app.kubernetes.io/name=vector -o wide
kubectl -n monitoring logs <vector-pod-on-that-node> --tail=50
talosctl -n <node-ip> get kmsglogconfigs
talosctl -n <node-ip> logs machined | tail
```

A node missing from the DaemonSet's pods means a scheduling problem (taints, resources). A running pod but no lines from that node means the Talos logging destination is missing or wrong on that node: compare its machine config with the others. Vector exposes its own metrics on port 9598 for Prometheus.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/vector/values.yaml), [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/vector.yaml), [Observability](Observability).
