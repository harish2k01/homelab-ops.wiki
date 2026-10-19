# 🧩 Node Feature Discovery

NFD discovers hardware features and labels nodes. It runs a master, garbage collector, and node worker DaemonSet in **monitoring**. These labels are scheduling inputs, not merely dashboard metadata.

The critical integration here is **feature.node.kubernetes.io/cpu-model.hypervisor=none**. The [smartctl-exporter](Application-smartctl-exporter) DaemonSet selects that label so physical disks are monitored on eligible bare-metal nodes instead of virtual guests.

## When SMART exporters disappear or miss a node

```sh
kubectl get nodes -L feature.node.kubernetes.io/cpu-model.hypervisor
kubectl -n monitoring get deployment node-feature-discovery-master node-feature-discovery-gc
kubectl -n monitoring get daemonset node-feature-discovery-worker smartctl-exporter
kubectl -n monitoring get pods -o wide
kubectl -n monitoring logs deployment/node-feature-discovery-master --tail=100
```

Compare node classification to exporter placement. A virtualized or unclassified node being excluded is expected. If a known bare-metal node loses the label, inspect its NFD worker's logs and scheduling before modifying the exporter selector.

## When hardware labels are stale

```sh
kubectl -n monitoring logs daemonset/node-feature-discovery-worker --tail=100
kubectl get nodefeatures.nfd.k8s-sigs.io -A
```

Check worker discovery failures, master updates, and permission errors. If the NodeFeature kind is unavailable, use worker/master logs and node labels rather than assuming every upstream feature is enabled.

Do not manually label a VM as bare metal simply to make a monitoring pod appear: privileged disk collection would then target the wrong environment. Correct discovery or the documented hardware classification, then verify the actual SMART metrics reach Prometheus. NFD health alone is not physical disk health.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/node-feature-discovery/values.yaml), [SSD monitoring design](Physical-SSD-monitoring).
