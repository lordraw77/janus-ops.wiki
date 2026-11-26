# Questions you may have

*Help* — Quick answers to what people ask first.

- **A host shows “No agent”.** It has no Janus agent: that is normal for switches, NAS and other devices, which are watched with network checks and SNMP. Install the agent from the host page if you want metrics.
- **The agent cannot connect.** With the internal certificate authority (`JANUS_TLS=internal`), `JANUS_DOMAIN` must be the name or IP the agents use, so the certificate matches. Agents need outbound access to the server on port 443.
- **I do not see a menu entry.** Your role does not have its permission. Ask an administrator, who can see the permissions in **Users & roles**.
- **Traps do not show up.** Check that the receiver is started, that the community matches and that the source address of the device is the address of a host in the inventory.
- **The AI Copilot is off.** An administrator has to add a provider and a tested model in **Settings → AI providers**, or set `JANUS_AI_BASE_URL` and `JANUS_AI_MODEL`.
- **I forgot the administrator's password.** Use the break-glass account (`make breakglass`) and set a new one from **Users & roles**.
- **Is my data sent anywhere?** Only to the AI endpoint you configured, and only when someone asks the Copilot or Operate. Secrets are never sent to it.

More: the **README**, the roadmap in `docs/PLAN.md` and the AI provider notes in `docs/AI_PROVIDERS.md` are in the repository; the website is at lordraw77.github.io/janus-ops.

---

← [My account and two-factor authentication](My-account-and-two-factor-authentication) · [Home](Home)
