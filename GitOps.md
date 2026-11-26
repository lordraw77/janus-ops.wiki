# GitOps

*Automation* — Compose stacks that follow a Git repository.

**Needs:** `inventory.read` to look, `gitops.manage` to change, `gitops.deploy` to deploy

![GitOps stacks](images/gitops.png)

<sub>Each stack points a Compose file in a Git repository at a Docker host. The page lists the stacks and, for the selected one, its deploys.</sub>

Create a stack with **New stack**: a **name**, the **node** it runs on (it needs the Janus agent), the **repository** address (https), an optional **access token** from the vault for a private repository, the **branch** and the **Compose file**. **Deploy now** pulls the repository and brings the stack to the committed state; every deploy is recorded with its commit and result.

![The New GitOps stack form](images/gitops-new.png)

<sub>The form for a new stack.</sub>

---

← [Workflows](Workflows) · [Home](Home) · [SSH Bastion](SSH-Bastion) →
