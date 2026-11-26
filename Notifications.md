# Notifications

*Monitoring* — Tell the right people through the right channel, when it matters.

**Needs:** `notifications.manage` (administrators by default)

![Channels, rules and deliveries](images/notifications.png)

<sub>Channels at the top, then the rules that route problems to them, then the recent deliveries with their result.</sub>

### Channels

A channel is where a message goes: **e-mail** (SMTP, with or without login, STARTTLS or TLS), **Telegram**, **webhook** (JSON, with an optional HMAC signature), **Discord**, **Slack** or **ntfy**. Press **Test** to send a message; secrets such as passwords, tokens and URLs are stored encrypted and never shown again.

![A new channel](images/notifications-new-channel.png)

<sub>Choosing the kind of channel shows the fields it needs.</sub>

### Rules

A rule sends **hard** problems to a channel when they reach a **minimum state** (warn, unknown or crit), optionally only for some **environments**, **hosts** or **kinds of check**, and optionally **escalates after a delay** if nobody acknowledges. Acknowledged problems, hosts in downtime, unreachable children and flapping checks stay quiet. A recovery is notified too.

![A new rule](images/notifications-new-rule.png)

<sub>A rule: the channel, the minimum state, the filters and the escalation delay.</sub>

---

← [SNMP traps](SNMP-traps) · [Home](Home) · [Ansible](Ansible) →
