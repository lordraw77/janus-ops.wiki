# Inventory

*Infrastructure* — Every host, once: address, environment, tags, groups, capabilities and services.

**Needs:** `inventory.read` to look, `inventory.manage` to change

![The list of nodes](images/inventory-nodes.png)

<sub>The **Nodes** tab. Search by name, address or tag, filter by environment, group or capability and sort by any column. Click a host name to open its page; **SSH** and **Files** open it in the bastion.</sub>

### Adding a host

1. Press **New node**, give it a **name** and an **IP address or FQDN**, and choose its **environment**.
2. Optionally set **Depends on (parent)**: when the parent (a switch, a hypervisor) is down, its children are shown as unreachable and do not notify.
3. Add **tags** (free words, comma-separated) and tick the **groups** it belongs to.
4. Tick the **capabilities** that apply. A capability that logs in needs a credential of the right kind: **SSH target** (port, user, jump host), **Janus agent**, **Proxmox node**, **Docker host** (via the agent or over SSH) and **SNMP device** (v2c or v3).
5. Optionally add **services** the host runs (a database, a web server) that Janus-Ops reads over the network.

![The New node form](images/inventory-new-node.png)

<sub>The form for a new host. A host with no capability is still useful: you can monitor it with network checks.</sub>

### Groups, tags and discovery

- **Groups** are sets of hosts, with **Ansible variables** for the playbooks that run against them.
- **Tags** are created by typing them on a host; this tab lets you rename or delete them everywhere.
- **Discovery** scans a network (CIDR, up to 4096 addresses) for hosts that answer on a TCP port. Found hosts can be **added to the inventory** or **ignored**, and a network can be saved to be scanned again on a schedule.

![Groups](images/inventory-groups.png)

<sub>Groups with their number of members and Ansible variables.</sub>

![Network discovery](images/inventory-discovery.png)

<sub>Discovery: scan a range, then add the hosts it found.</sub>

> 💡 **Tip** — **Environments** (prod, staging, lab, dmz, your own) are managed in **Settings → General**. A role can be limited to some environments, groups or tags, so a team only sees its hosts.

---

← [Dashboard](Dashboard) · [Home](Home) · [A host page: agent, checks and charts](A-host-page-agent-checks-and-charts) →
