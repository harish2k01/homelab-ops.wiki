# 📋 Technical reference

Use these tables when a procedure needs an exact address or resource mapping.
They support the explanatory chapters; they are not a substitute for a service's
operating guide. Kubernetes-assigned ClusterIPs, pod names, and status can change,
so refresh the listed commands when the stored value no longer matches.

| Reference | Contents |
|---|---|
| [Live network reference](Live-network-reference) | Node/LAN addresses, LoadBalancer allocation, DNS and tunnel origins, all HTTPRoutes, backend ports, Services, and certificate names |
| [Live storage reference](Live-storage-reference) | PVC → PV → CSI handle, NFS server/export, Longhorn replica placement, database instances, and backup observations |
| [Live cluster status](Live-cluster-status) | Dated controller/Application health, active issues, and Argo source revisions |
| [Application catalog](Application-catalog) | Every Application on `main` with its sources and live state (1 December 2026), plus retired Applications |
| [Historical delivery pipeline](Current-GitOps-workflows) | Behavior before the PR #265 workflow replacement |

The live references were checked on 19 October 2026, with a summary of later changes at the top of each (1 December 2026), using read-only cluster and
monitoring access. Domains, addresses, mount paths, and infrastructure identifiers
are intentionally included; credentials and key material are not.
