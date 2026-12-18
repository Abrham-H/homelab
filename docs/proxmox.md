# Proxmox and storage

## Nodes

| Node | Hardware | Role |
|---|---|---|
| Proxmox node 1 | Lab server | Runs the Kubernetes VMs |
| Proxmox node 2 | HPE ProLiant MicroServer Gen10 Plus | ZFS RAID10, being joined into a Proxmox cluster; will host a separate Docker Swarm |

## Why ZFS RAID10

RAID10 mirrors pairs of disks and stripes across the pairs. It survives a disk failure in each mirror, rebuilds quickly and gives good random I/O for VMs. ZFS adds checksums, snapshots and compression.

## Keeping workloads apart

Docker Swarm runs on its own node, separate from Kubernetes. One platform's experiments can't take down the other, and I can compare the two orchestrators side by side.

```mermaid
flowchart LR
    subgraph c["Proxmox cluster (in progress)"]
        n1["Node 1<br/>Kubernetes VMs"]
        n2["Node 2<br/>ZFS RAID10<br/>Docker Swarm"]
    end
    n1 <-.->|"cluster link"| n2
```

## Next steps

- Finish the two-node Proxmox cluster (with a quorum device).
- Back up VMs with snapshots and an off-node copy.
- Semaphore UI is running and in testing: Ansible playbooks to set up and update the nodes and VMs the same way every time.
