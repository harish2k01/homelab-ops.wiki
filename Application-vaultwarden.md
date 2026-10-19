# 🔐 Vaultwarden password vault

Vaultwarden is the Bitwarden-compatible service at **https://vaultwarden.k8s.harish2k01.xyz**, namespace `vaultwarden`. Clients can display cached vault entries while the server is down; test a real sync to verify backend access.

## How this installation is wired

HTTPRoute `vaultwarden` → Service `vaultwarden:80` → Deployment `vaultwarden`. Longhorn PVC `vaultwarden` (128Mi) retains application data at `/data`. No external database is configured in the values, so the local database/data directory and attachments must be preserved together.

`DOMAIN` selects the canonical HTTPS hostname. `SIGNUPS_ALLOWED=false` intentionally blocks open registration. SMTP uses `smtp.mail.me.com:587` with STARTTLS; optional credentials reference `vaultwarden-secret`. Missing SMTP credentials can break invitations while existing-user login works. Users, organizations, and administrative settings live in application state, not Helm definitions.

## Clients cannot sync or the web vault fails

```sh
kubectl -n vaultwarden get deployment vaultwarden
kubectl -n vaultwarden logs deployment/vaultwarden --tail=120
kubectl -n vaultwarden get pvc vaultwarden
kubectl -n vaultwarden get endpointslice -l kubernetes.io/service-name=vaultwarden
```

Expect a ready backend, Bound claim, and ready Service endpoints. Database-lock/full-disk/read-only errors point to storage. Match logs to the failing sync attempt; client cached entries alone do not prove successful server writes.

```sh
kubectl -n vaultwarden port-forward service/vaultwarden 8080:80
```

Use `http://127.0.0.1:8080/alive` for backend health. Use the normal HTTPS hostname for full web-vault tests because browser cryptography needs a secure context. If backend health works but HTTPS fails, inspect route conditions and [Networking](Networking-and-access). Wrong redirects/links call for comparing `DOMAIN` with the hostname.

## Invitations, registration, or mail fails

Registration is disabled deliberately; use the intended invitation/admin process. For email, inspect logs around one test and check Secret presence:

```sh
kubectl -n vaultwarden get secret vaultwarden-secret
kubectl -n vaultwarden get events --sort-by=.lastTimestamp
```

SMTP authentication errors suggest the Secret/provider account; timeouts suggest egress/provider availability. Disabling SMTP TLS does not repair a bad password. No credential payload is needed in a public incident note.

## Restore without losing the vault

Use an application-consistent backup of database, attachments, sends, configuration, and required key material in the data directory. Copying a busy SQLite database is not automatically consistent: use the supported backup procedure or a coordinated stopped-data backup. Preserve data ownership and store backups securely.

After restoring, verify login, client sync, an attachment, and an organization item. Replication is not an independently retained backup. [Live storage reference](Live-storage-reference) records actual backup availability; never delete/recreate this claim as a generic restart procedure.

## Configuration sources

- [Application](https://github.com/harish2k01/homelab-ops/blob/main/argocd-apps/vaultwarden.yaml).
- [Values](https://github.com/harish2k01/homelab-ops/blob/main/charts/vaultwarden/values.yaml).
- [Supporting manifests](https://github.com/harish2k01/homelab-ops/tree/main/manifests/vaultwarden).
