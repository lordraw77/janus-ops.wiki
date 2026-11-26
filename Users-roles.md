# Users & roles

*Administration* — Who can sign in and what they can do.

**Needs:** `users.read` to look, `users.manage` and `roles.manage` to change

![Users](images/users.png)

<sub>Users come from the LDAP directory. Create, edit, set a password, assign roles, disable or delete; reset a user's two-factor authentication.</sub>

![Roles and permissions](images/roles.png)

<sub>A role is mapped to an LDAP group and has a set of permissions, shown as a grid; the lower part explains every permission. A user with several roles gets the union.</sub>

- Built-in roles: **admin** (everything), **operator** (inventory, SSH, agents, monitoring and containers) and **auditor** (read-only plus the audit log).
- Create **custom roles**; the LDAP group is created for you. A role can see **all hosts** or only those matching rules on environment, tag, group, capability or specific hosts.
- Permission changes apply at once, also to people already signed in. Only administrators can grant the admin role, and nobody can delete, disable or demote themselves.
- Sessions last 8 hours and end after 1 hour without activity. After 5 wrong passwords a user is locked for 15 minutes.

> 💡 **Tip** — If the directory is down, the **break-glass** local administrator still signs in: `make breakglass` creates it or rotates its password, and every use is audited.

---

← [Operate](Operate) · [Home](Home) · [Audit log](Audit-log) →
