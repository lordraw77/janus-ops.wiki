# Check templates

*Infrastructure* — Ready-made sets of checks for a service or a device.

**Needs:** `inventory.read` to look, `monitoring.manage` to apply and edit

A template bundles the checks, thresholds and macros for something you run — PostgreSQL, Apache, Proxmox, Docker, Kubernetes, a NAS… — and says what it **needs** (the agent, a capability, a credential). Janus-Ops ships many; you can copy and change them or write your own.

![The template catalog](images/templates.png)

<sub>The catalog, with category filter and search. **Apply** puts a template on one or more hosts; the copy button duplicates it so you can edit your own version.</sub>

![Applying a template](images/templates-apply.png)

<sub>Applying a template: pick a host (one with the agent, when the template needs it), see the checks it will create, fill in the macros — here the systemd unit — and **Preview** before **Apply to node**. The checks it creates stay linked to the template.</sub>

On the **SNMP OIDs** tab you keep a catalog of OIDs with name, unit and device type. Tick several entries and press **New template from N selected** to turn them into a template with one check per OID (table columns become one check per instance).

---

← [Credentials](Credentials) · [Home](Home) · [Containers](Containers) →
