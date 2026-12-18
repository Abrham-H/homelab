# Kubernetes cluster

## Design

- **Installer:** kubeadm, two nodes running as VMs on Proxmox VE.
- **API access:** kube-vip publishes one virtual IP for the Kubernetes API. `kubectl` always talks to that address, so it keeps working when a node is down.
- **Ingress:** Traefik receives incoming web traffic and routes it to services by hostname.
- **Storage:** an NFS share is the default StorageClass, so a PersistentVolumeClaim gets a volume without extra steps.
- **Deployments:** a CI/CD pipeline with GitHub Actions is started but not finished yet.

```mermaid
flowchart TB
    kubectl["kubectl"] --> vip{{"kube-vip virtual IP"}}
    vip --> cp1["Node 1"]
    vip --> cp2["Node 2"]
    subgraph svc["Workloads"]
        ing["Traefik ingress"] --> s1["Service A"]
        ing --> s2["Service B"]
    end
    s1 --> pvc1[("PVC")]
    s2 --> pvc2[("PVC")]
    pvc1 --> nfs[("NFS StorageClass")]
    pvc2 --> nfs
```

## What I learned

- How the control plane and kubelet fit together, by setting them up with kubeadm instead of a managed service.
- Why a highly available API needs a stable address, and how kube-vip provides one.
- How Ingress, Services and Pods route traffic, and how to debug them when routing fails.
- How PersistentVolumes and StorageClasses work, and what NFS can't do (no replication), which is why Longhorn is next.

## Next steps

1. Finish CI/CD with GitHub Actions, then move to Argo CD so the cluster state comes from Git (GitOps).
2. Prometheus, Grafana and Alertmanager for metrics, dashboards and alerts; Loki for logs.
3. cert-manager with Let's Encrypt for HTTPS on every service.
4. Longhorn for replicated storage.
