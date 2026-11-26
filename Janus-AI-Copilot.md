# Janus AI Copilot

*AI* — A second pair of eyes on a failing service, with plans a person approves.

**Needs:** `ai.use`; operational tools need `ai.operate`

Pick an open problem and press **Diagnose**. The model receives the inventory entry of the host (no secrets), its recent metrics, the checks and the audit trail, plus the traps it sent and the hypervisor it runs on, and can **look at the host through tools** (read-only commands over MCP). It answers with a cause and a list of **proposed actions**, each with its risk.

![A diagnosis](images/ai-copilot.png)

<sub>A diagnosis of a failing check. The model connected the failed web check with the interface that flapped in the traps, and proposes steps in order of risk.</sub>

- **Approve**, **Reject** or **Edit** every step. Nothing runs without a person; an approved step runs through the agent or SSH and its output is kept.
- **Second opinion** asks another model to review the diagnosis.
- **Generate code for a node (IaC)** writes an Ansible playbook, a Compose file or a shell script from the host's inventory and metrics. The result is text to read and edit: nothing is run or deployed from there.
- Past diagnoses of a problem are kept and can be reopened.

> ⚠️ **Warning** — The data is sent to the AI endpoint you configured. Use a local engine (Ollama, vLLM) if it must not leave your network. Operational tools (restart a service, power a VM, run a command) are off unless an administrator turns them on in **Settings → AI models & tools** and the environment is not set to *action plan only*.

---

← [SSH Bastion](SSH-Bastion) · [Home](Home) · [Operate](Operate) →
