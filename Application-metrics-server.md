# 📏 metrics-server

metrics-server serves the Kubernetes resource-metrics API (`metrics.k8s.io`). `kubectl top`, Headlamp's usage columns and any HorizontalPodAutoscaler on CPU or memory read from it. Prometheus does not depend on it, and it keeps no history: it holds only the latest kubelet readings.

It runs in `kube-system` from the upstream `kubernetes-sigs` chart 3.14.0 with image **v0.9.1** and one replica. Before 30 November 2026 it was applied by hand; it is now an Argo CD Application.

| Setting | Why |
|---|---|
| `--kubelet-insecure-tls` | Talos kubelets serve self-signed certificates, so metrics-server cannot verify them. Removing the flag needs Talos `rotate-server-certificates` plus a kubelet serving-certificate approver |
| ServiceMonitor (`release: kube-prometheus-stack`) | Prometheus scrapes metrics-server's own health |

## When `kubectl top` fails

```sh
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl -n kube-system get deploy metrics-server
kubectl -n kube-system logs deploy/metrics-server --tail=50
kubectl top nodes
```

The APIService should be `Available=True`. `ServiceUnavailable` there means no ready metrics-server pod. Errors scraping one node in the logs point to that node's kubelet (port 10250) rather than metrics-server. A new node shows no data for the first scrape interval.

Do not add `--metric-resolution` or other flags in `args` that the chart already sets: a duplicated flag makes the container exit at start-up.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/metrics-server/values.yaml), [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/metrics-server.yaml).
