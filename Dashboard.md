# Dashboard

*Infrastructure* — What is up, what is down and what needs attention, refreshed every 10 seconds.

- **Control plane**: TimescaleDB, schema and PostgreSQL status, and the version of Janus-Ops.
- **Hexagon of hosts**: the share of hosts that are up, with the count of hosts up, down, unreachable (a parent is down), in downtime or without an agent, and below it the number of checks in each state (OK, Warn, Crit, Unknown, Pending).
- **Unhandled problems**: critical and warning checks nobody has acknowledged. The panel never grows past the height of the hexagon panel: when there are more problems it scrolls, with the column headers kept in view. Click a column to sort; **All problems** opens the full list.
- **A card per host**: agent state, uptime, CPU, RAM and the fullest file system with bars, a CPU sparkline, the load and the number of failed systemd units. The two buttons open an SSH terminal and the file browser.

![The dashboard](images/dashboard.png)

<sub>The health panel (left) holds the **Order** and **Cards** selectors for the host cards below. Hosts without an agent are monitored by network checks or SNMP only.</sub>

### Ordering and shrinking the cards

- **Order → Name** sorts the cards by host name; the button next to it switches between **A → Z** and **Z → A**.
- **Order → Load** puts the busiest host first (or last): pick the metric — **CPU**, **RAM**, **Disk** or **Load** — and flip the direction with the button. Hosts that do not report that number always come last.
- **Order → Free** lets you place the cards yourself: drag a card by the handle on its left and drop it before another one (or in the box that appears at the end of the list). **Reset** goes back to the default order; a new host shows up after the ones you placed.
- **Cards → Compact** shrinks each card to two lines: the name, address, environment and the terminal and file buttons, then the state, the uptime and just the numbers for CPU, disk and load (and the failed units, if any). **Expanded** brings the bars and the chart back.

![The compact view](images/dashboard-compact.png)

<sub>The compact view, ordered by CPU load, busiest first. Amber and red numbers are above 85% and 95%.</sub>

> 💡 **Tip** — The order and the view are saved in your browser, so each person keeps their own and a colleague's choice never changes yours.

---

← [Signing in and finding your way](Signing-in-and-finding-your-way) · [Home](Home) · [Inventory](Inventory) →
