# Dashboard

*Infrastructure* — What is up, what is down and what needs attention, refreshed every 10 seconds.

- **Control plane**: TimescaleDB, schema and PostgreSQL status, and the version of Janus-Ops.
- **Hexagon of hosts**: the share of hosts that are up, with the count of hosts up, down, unreachable (a parent is down), in downtime or without an agent, and below it the number of checks in each state (OK, Warn, Crit, Unknown, Pending).
- **Unhandled problems**: critical and warning checks nobody has acknowledged, newest first. Click a column to sort; **All problems** opens the full list.
- **A card per host**: agent state, uptime, CPU, RAM and the fullest file system with bars, a CPU sparkline, the load and the number of failed systemd units. The two buttons open an SSH terminal and the file browser.

![The dashboard](images/dashboard.png)

<sub>Hosts without an agent (the grey ones) are monitored by network checks or SNMP only.</sub>

---

← [Signing in and finding your way](Signing-in-and-finding-your-way) · [Home](Home) · [Inventory](Inventory) →
