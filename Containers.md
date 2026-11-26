# Containers

*Infrastructure* — The Docker hosts of your inventory, in one place.

**Needs:** `inventory.read` to look, `containers.manage` to act, `containers.exec` for a shell

Give a host the **Docker** capability. **Via agent**: install or reinstall the agent with **Allow Docker**; it relays the Docker Engine API through its outbound tunnel (a root-equivalent permission, written in the host's local policy). **Via SSH**: the SSH user must be allowed to use Docker and Janus-Ops forwards the Docker socket over SSH.

![Containers of a host](images/containers.png)

<sub>Containers of one host (or **All hosts**), grouped by Compose project, with state, health, CPU, memory, network, disk I/O, ports and stack. The icons on each row open logs, a shell, stats, check for a newer image, update, restart, pause and remove.</sub>

![Container logs](images/containers-logs.png)

<sub>Logs of a container, live if you wish. Environment variables are listed by name only.</sub>

- **Stacks**: Compose projects, with start, stop, restart, **down** and **down with volumes** for a whole stack, **New stack** to deploy a Compose file and **Edit** to change it.
- **Images**: size, age and use; **Pull**, **Prune dangling** and **Prune unused**.
- **Volumes** and **Networks**: what exists and what is in use.
- **Disk**: what Docker takes on the host, by images, containers, volumes and build cache.

![Compose stacks](images/containers-stacks.png)

<sub>Stacks with the number of services and how many are running.</sub>

![Images](images/containers-images.png)

<sub>Images, with a filter and the prune actions.</sub>

> 💡 **Tip** — Every action and every shell on a container is written to the audit log. Spinners show while a host answers; a host that does not respond does not block the others in **All hosts**.

---

← [Check templates](Check-templates) · [Home](Home) · [Proxmox VE](Proxmox-VE) →
