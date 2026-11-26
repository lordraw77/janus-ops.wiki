# Credentials

*Infrastructure* — The vault: every secret encrypted, none ever shown by mistake.

**Needs:** `inventory.read` to list, `credentials.manage` to create, `credentials.reveal` to show a secret

![The list of credentials](images/credentials.png)

<sub>Each credential shows its type, user, the SSH key fingerprint or Proxmox token and **which hosts use it**.</sub>

Credentials hold SSH keys (OpenSSH or PEM, with passphrase), passwords, Proxmox tokens or user and password, PostgreSQL and FRITZ!Box logins, SNMP communities and SNMPv3 users, and generic secrets. Each secret is encrypted with **its own key**, wrapped by the master key (`JANUS_SECRET_KEY`, or an external OpenBao / Vault). They are **write-only**: no page and no API returns them, and they never reach the browser or the audit log. A credential used by a host cannot be deleted.

![The New credential form](images/credentials-new.png)

<sub>A new SSH key: paste the private key (and its passphrase, if it has one). The form checks it and shows its fingerprint afterwards, the same as `ssh-keygen -l`.</sub>

### Show a secret

If your role has `credentials.reveal` (administrators by default) every credential has a **Show** button. The secret opens in a window for **30 seconds**, with a **Copy** button. The view is written to the audit log **before** the secret is returned, and the answer is never cached.

![Showing a secret](images/credentials-reveal.png)

<sub>The secret of a Proxmox token, shown once for 30 seconds. “This view was recorded in the audit log.”</sub>

> 💡 **Tip** — To move credentials to another installation use **Settings → Backup & restore**: the file carries them encrypted with a passphrase of your choice.

---

← [A host page: agent, checks and charts](A-host-page-agent-checks-and-charts) · [Home](Home) · [Check templates](Check-templates) →
