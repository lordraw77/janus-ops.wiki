# Workflows

*Automation* — Steps that run when something happens, with approvals where you want a person.

**Needs:** `workflow.manage` to build, `workflow.run` to run, `workflow.approve` to approve

![A workflow](images/workflows.png)

<sub>A workflow with its description, a **Run now** button and the list of its runs.</sub>

A workflow starts from a **trigger** — by hand, on an interval, when an **alert** fires (any check or a chosen one) or by a **webhook** — and runs up to 20 steps: **Command** on a host, **Notification** to a channel, and **Approval**, which waits for a person. A step can run only if an earlier one succeeded, failed or printed some text, and can continue after a failure.

![The visual editor](images/workflows-editor.png)

<sub>The editor draws the steps as a graph: drag to reorder, connect a step to another with the amber dot to run it only after that outcome, and use **Tidy up** to lay it out. **Form** and **JSON** views show the same workflow.</sub>

> ⚠️ **Warning** — A destructive command and every approval step ask for a person, so a workflow cannot restart a service on its own unless you built it that way.

---

← [Ansible](Ansible) · [Home](Home) · [GitOps](GitOps) →
