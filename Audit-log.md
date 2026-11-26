# Audit log

*Administration* — An unalterable record of who did what.

**Needs:** `audit.read`

![The audit log](images/audit.png)

<sub>Each event has a number, time, actor, action, target, source address and details. Filter by action prefix, actor, host or group. The badge at the top says whether the **hash chain** is intact.</sub>

Events are chained with hashes, so removing or editing one breaks the chain and the badge says so. Sign-ins and failures, changes to users, hosts and credentials, secret views, terminal sessions and transfers, container actions, AI requests and approvals, and configuration exports are all recorded. Secrets are never in it.

---

← [Users & roles](Users-roles) · [Home](Home) · [Archive](Archive) →
