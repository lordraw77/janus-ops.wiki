# Problems

*Monitoring* — Open problems, their history and planned downtimes.

**Needs:** `inventory.read` to look, `monitoring.manage` to acknowledge and schedule

![Open problems](images/problems.png)

<sub>Open problems with filters for text, host, group, environment and state. Select several rows for a bulk action.</sub>

- **Acknowledge** (✓) says someone is on it, with a comment; acknowledged problems stop notifying.
- **Close** (⊗) closes a problem by hand when the cause is gone.
- Children of a host that is down are shown as **unreachable** and do not notify.

![Acknowledging a problem](images/problems-ack.png)

<sub>The comment you write is kept with the problem and in the audit log.</sub>

![Problem history](images/problems-history.png)

<sub>**History**: every problem that is over, with its duration and how it ended (recovered or closed by a person).</sub>

![Downtimes](images/problems-downtimes.png)

<sub>**Downtimes**: a window in which problems are recorded but nobody is notified — for a host, one check or a whole group. Schedule one from here or with **Downtime** on a host page.</sub>

---

← [Proxmox VE](Proxmox-VE) · [Home](Home) · [SNMP traps](SNMP-traps) →
