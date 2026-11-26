# Ansible

*Automation* — Playbooks run against your inventory, with live output.

**Needs:** `ansible.read` to look, `ansible.manage` to edit, `ansible.run` to run

![Ansible playbooks](images/ansible.png)

<sub>Sources on the left, the editor in the middle and the runs below. Playbooks are stored as versions in the catalog; a run uses the version it started with.</sub>

- The **dynamic inventory** comes from the database: your groups, their variables and the SSH capability and credential of each host. Nothing to write by hand.
- A playbook can have a **survey**: the questions asked before it runs (the target group, a version, a switch).
- The output of a run streams live and is kept with its result.

---

← [Notifications](Notifications) · [Home](Home) · [Workflows](Workflows) →
