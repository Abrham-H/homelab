# Homelab: Kubernetes on Proxmox

My self-built and self-run lab for learning cloud-native infrastructure. It is a two-node Kubernetes cluster on Proxmox VE with a highly available API, ingress, shared storage and central logins with Keycloak. Everything here is planned, built, broken and fixed by me.

**Certifications:** LPIC-1 ✅ · CKA (in preparation) · Terraform Associate (in preparation)

**Next:** higher diploma (HF) in *Cloud-native, DevOps and Containers*, starting February 2027

## Architecture

```mermaid
flowchart TB
    user(["Browser"]) --> cf["Cloudflare DNS<br/>own domain"]
    cf --> router["Home router / firewall"]

    subgraph pve1["Proxmox VE: node 1"]
        subgraph k8s["Kubernetes cluster (kubeadm, 2 nodes)"]
            vip{{"kube-vip<br/>virtual IP for the API"}}
            api["Kubernetes API"]
            traefik["Traefik<br/>ingress / reverse proxy"]
            apps["Apps and services"]
        end
    end

    nfs[("NFS<br/>default StorageClass")]

    subgraph pve2["Proxmox VE: node 2 (HPE MicroServer Gen10 Plus, ZFS RAID10)"]
        swarm["Docker Swarm<br/>kept separate from Kubernetes"]
    end

    subgraph lab["Test lab"]
        nix["NixOS Docker Swarm<br/>+ LDAP"]
    end

    admin(["kubectl"]) --> vip
    kc["Keycloak<br/>central logins (SSO)"] -->|"login"| traefik
    vip --> api
    router --> traefik
    traefik --> apps
    apps -->|"persistent volumes"| nfs
    pve1 -.->|"being clustered"| pve2

    gha["GitHub Actions<br/>CI/CD"]:::planned -.->|"deploy"| vip
    argo["Argo CD (GitOps)"]:::planned -.-> api
    certm["cert-manager +<br/>Let's Encrypt"]:::planned -.-> traefik
    longhorn[("Longhorn<br/>replicated storage")]:::planned -.-> apps
    mon["Prometheus + Grafana<br/>metrics and dashboards"]:::planned -.->|"scrape"| apps
    sem["Semaphore UI<br/>Ansible runs (in testing)"]:::testing -->|"configure VMs"| pve1
    sem --> pve2
    wazuh["Wazuh<br/>security monitoring"]:::planned

    classDef planned stroke-dasharray: 5 5,fill:#f6f6f6,color:#555
    classDef testing fill:#fff4d6,stroke:#c9a227,color:#333
```

*Yellow box: running, in testing. Dashed boxes: on the to-do list below.*

## What runs where

| Part | What it does | Why I chose it |
|---|---|---|
| **Proxmox VE** | Hypervisor for all lab VMs | Open source, clustering and ZFS built in |
| **kubeadm** | Builds the Kubernetes cluster | The "hard way" that matches the CKA exam, no managed shortcuts |
| **kube-vip** | One virtual IP in front of the Kubernetes API | Keeps the API reachable when a node goes down |
| **Traefik** | Ingress controller and reverse proxy | Simple routing by hostname, works well with Let's Encrypt |
| **NFS** | Default StorageClass for persistent volumes | Shared storage that both nodes can use |
| **Cloudflare** | DNS for my own domain | Public names for the services |
| **Keycloak** | Identity provider: one login for the services (single sign-on) | Open source, OpenID Connect and SAML, no logins scattered across apps |
| **Semaphore UI** | Web interface to run Ansible playbooks (in testing) | Repeatable server setup with a history of every run |
| **ZFS RAID10** | Disk layout on the second Proxmox node | Redundancy and good performance for VMs |
| **NixOS + Docker Swarm + LDAP** | Separate test setup | Declarative OS configuration and central logins |

## Done

- [x] Two-node Kubernetes cluster with kubeadm on Proxmox
- [x] Highly available API with kube-vip
- [x] Traefik ingress and own domain via Cloudflare
- [x] NFS as default storage
- [x] Second Proxmox node with ZFS RAID10
- [x] NixOS Docker Swarm test setup with LDAP
- [x] Keycloak for central logins (single sign-on)

## In testing

- [ ] Semaphore UI: running, now testing Ansible playbooks for the VMs and nodes

## To do

**Automation**
- [ ] CI/CD with GitHub Actions: build and deploy on every push (started, not finished)
- [ ] GitOps with Argo CD
- [ ] Infrastructure as Code with Terraform

**Monitoring and logging**
- [ ] Prometheus for metrics from nodes, pods and services
- [ ] Grafana dashboards
- [ ] Alertmanager for alerts
- [ ] Loki for central logs
- [ ] Wazuh for security monitoring

**Security and storage**
- [ ] HTTPS everywhere with cert-manager and Let's Encrypt
- [ ] Replicated storage with Longhorn
- [ ] Proxmox cluster with both nodes
- [ ] Backups of VMs and volumes

More detail: [Kubernetes](docs/kubernetes.md) · [Proxmox and storage](docs/proxmox.md) · [Test lab](docs/test-lab.md)
