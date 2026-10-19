# 🔔 Robusta alert enrichment

Robusta runs **robusta-runner** and **robusta-forwarder** in **monitoring**. It supplies Kubernetes event/alert enrichment and operational notifications; the configured sink is a credential-backed **Discord** destination named **homelab_discord**. HolmesGPT is disabled.

Robusta is separate from Prometheus scraping and Alertmanager delivery. A healthy Robusta Deployment does not prove an Alertmanager alert reached Discord, and a failed Robusta notification does not mean metrics collection stopped.

## When notifications or enrichments are missing

```sh
kubectl -n monitoring get deployment robusta-runner robusta-forwarder
kubectl -n monitoring logs deployment/robusta-runner --tail=100
kubectl -n monitoring logs deployment/robusta-forwarder --tail=100
kubectl -n monitoring get events --sort-by=.lastTimestamp
```

Determine whether the expected trigger is a Kubernetes event, a Prometheus/Alertmanager alert, or a scheduled playbook. Then check the corresponding playbook match and sink selection. Look for webhook delivery/authentication/rate-limit errors without sharing webhook URLs.

If the source is Prometheus, verify that the rule is firing and its forwarding path reaches Robusta. The empty `globalConfig.prometheus_url` in Helm does not by itself prove no automatic connection exists; inspect rendered/runtime configuration.

## When resource recommendations are missing

The configured KRR arguments use **336 hours** of history, p99 CPU, OOM data, and a memory buffer. Check the KRR Job and Prometheus history availability before interpreting an empty recommendation as spare capacity.

```sh
kubectl -n monitoring get jobs
kubectl -n monitoring get pods -o wide
```

Read the selected KRR job's logs for query/history errors. Recommendations need workload context and are not an instruction to reduce every resource limit automatically. Preserve current settings until the measurement period and relevant peaks are understood.

Sources: [Robusta values/playbooks](https://github.com/harish2k01/homelab-ops/blob/main/charts/robusta/values.yaml), [monitoring flow](Observability).
