# 🧅 Tor SOCKS proxy

The media namespace has an internal-only SOCKS Service **tor-proxy:9150**. In-cluster media clients can use **socks5h://tor-proxy.media.svc.cluster.local:9150**; clients in `media` can use the shorter `socks5h://tor-proxy:9150`.

The `h` matters: SOCKS5 hostname resolution is sent through the proxy rather than using the client's ordinary resolver. This is a proxy for explicitly configured clients, not a transparent cluster-wide tunnel. The image is `peterdavehello/tor-socks-proxy:latest` with `Always` pull policy, so a restarted pod may run a newer image without a chart-version change.

## When a media integration times out through the proxy

```sh
kubectl -n media get deployment tor-proxy
kubectl -n media get service tor-proxy
kubectl -n media get endpointslice -l kubernetes.io/service-name=tor-proxy
kubectl -n media logs deployment/tor-proxy --tail=100
```

Check Tor bootstrap progress and ready endpoints before changing the consuming application. A listening SOCKS port does not prove Tor reached the network or that the remote destination accepts Tor exits.

From an existing diagnostic environment with curl and access to the media network, compare an ordinary destination request with a `curl --proxy socks5h://tor-proxy.media.svc.cluster.local:9150 URL` request. Replace URL with the specific public target under investigation. Do not create a test workload or change application proxy configuration just to collect status.

## When only one indexer or provider fails

Inspect that client's proxy mode, DNS behavior, timeout, and target response. If other proxied requests succeed, investigate target blocking/rate limiting rather than restarting the entire media suite. Preserve the failed image ID and logs if behavior changed after a restart; `latest` can otherwise obscure the relevant change.

Sources: [values](https://github.com/harish2k01/homelab-ops/blob/main/charts/tor-proxy/values.yaml), [media integrations](Media-services).
