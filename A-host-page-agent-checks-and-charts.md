# A host page: agent, checks and charts

*Infrastructure* — Everything about one host on a single page.

Click a host name anywhere. The page has the **Janus agent** panel, the **checks** of the host and the **telemetry** charts. **Terminal** and **Files** at the top open the host in the SSH bastion.

![The agent panel of a host](images/node-agent.png)

<sub>The agent panel: version, system, key fingerprint, when it connected and its local policy (what the host allowed: command execution, shell, Docker).</sub>

### Installing the agent

1. On the host in the Inventory enable **SSH target** (root, or a user with passwordless `sudo`) and **Janus agent**.
2. Open the host page and press **Install via SSH**. Janus-Ops copies the agent, writes its configuration with a one-time enrolment token and starts the service; the host shows **Online** in a few seconds.
3. **Reinstall / upgrade** brings the binary to the server's version, **Update (signed)** lets the agent update itself with a signed release, **Revoke** refuses its key and **Uninstall** removes everything.
4. On Windows press **Install on Windows**: you get a PowerShell one-liner that trusts the server's certificate.

> 💡 **Tip** — The agent only opens **outbound** connections on port 443 (through an HTTP proxy if needed) and listens on nothing, so it works in segmented and air-gapped networks. While the server is unreachable it keeps up to 24 hours of samples and sends them when it comes back.

### Checks

![The checks of a host](images/node-checks.png)

<sub>Each check shows its state, what it does, the last output, its interval and the number of consecutive bad results needed to alert. Run it now, edit it or delete it with the buttons on the right.</sub>

- **Agent**: the agent is connected (created when the agent enrols).
- **Metric**: a telemetry series (CPU, memory, a file system…) compared with warn and crit thresholds, optionally averaged over a window.
- **Systemd**, **Port**, **Process** and **Logs**: failed units, a listening port, a process that must run, error words in a unit's journal or a log file — read through the agent.
- **TCP** and **HTTP(S)**: run by the server, no agent needed; the latency can have thresholds, and HTTP can expect a status and a text.
- **SNMP**: one numeric OID read from a NAS, a switch or a UPS. **Probe**: a measurement of PostgreSQL, Apache or Proxmox. **Backup**: guests without a recent Proxmox backup.

![The New check form](images/node-new-check.png)

<sub>A new check. **Describe what to watch** lets the AI draft it from a sentence: you read and edit it before saving.</sub>

A check changes state only after *N* consecutive bad results (the soft state becomes a hard one), flapping checks are recognised and kept quiet, and **Suggested checks** proposes CPU, memory, file systems, failed units and ports from what the agent reports — add them one by one or **Add all**.

### Telemetry

![Telemetry charts](images/node-telemetry.png)

<sub>Charts for CPU, memory, load, file systems, disk and network, over **5 minutes to 90 days**: short ranges come from the raw samples, long ones from continuous aggregates.</sub>

Below the charts: the **top processes** over the last minute, the **services found** on the host (so a template can propose checks for them), the **listening ports** and the **systemd** state.

---

← [Inventory](Inventory) · [Home](Home) · [Credentials](Credentials) →
