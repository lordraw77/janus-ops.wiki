# Proxmox VE

*Infrastructure* — Clusters, nodes, storage, guests and backups of your hypervisors.

**Needs:** `inventory.read`

Give each Proxmox host the **Proxmox** capability (port 8006, certificate check) with a credential: an **API token** (`user@realm!token`) or user and password (`root@pam`, no two-factor). Hosts of the same cluster appear as **one cluster**, and a host that is down does not hide it.

- **Overview**: quorum, nodes, storage and every VM and container, with start, shutdown, reboot and stop.
- **Guest actions**: snapshots, clone, migration, task logs and a **console in the browser** (LXC, VM serial port, node shell).
- **Backups**: audits the vzdump archives — no backup, a failed one, too old for the job's schedule, or not covered by any job.

> 💡 **Tip** — The **Copilot** knows which hypervisor a virtual machine runs on, so when a VM is in trouble it can also look at the host that carries it. The page stays empty until a host has the Proxmox capability.

---

← [Containers](Containers) · [Home](Home) · [Problems](Problems) →
