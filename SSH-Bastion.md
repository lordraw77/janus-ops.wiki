# SSH Bastion

*Automation* — Terminals, files and snippets in the browser, with the keys kept on the server.

**Needs:** `ssh.connect`, `sftp.transfer`, `snippets.manage`; recordings of everybody need `audit.read`

Open a terminal on any host with the SSH capability from here, from **SSH** in the inventory or from the host page. The browser runs xterm.js over a WebSocket and Janus-Ops opens the SSH connection with the credential from the vault, so **keys and passwords never reach the browser**. A jump host set on the host is used automatically.

![A terminal session](images/terminal-session.png)

<sub>A terminal on web-01. Open several in tabs; **Open via agent** gives a shell through the agent where SSH is not reachable.</sub>

- **Host keys are pinned on first use.** The server key is fetched before authenticating and stored; if it changes later the connection is refused and no credential is sent until someone resets the pin in **Host keys**.
- **Broadcast** types into several terminals at once; the ones that receive your keystrokes are highlighted.
- **Sessions are recorded** (output only) and can be replayed from **Recorded sessions**. Everyone sees their own; users with `audit.read` see them all.
- Terminals close after 30 minutes without input, and as soon as your Janus-Ops session ends.

![The file browser](images/terminal-files.png)

<sub>**Files**: browse a host over SFTP, download, upload (drag and drop), rename, create folders and delete. Uploads never overwrite unless you tick **Overwrite**.</sub>

![Snippets](images/terminal-snippets.png)

<sub>**Snippets**: commands you reuse, personal or shared. The server types them, so the audit log records exactly what was sent to which host.</sub>

![Recorded sessions](images/terminal-recorded.png)

<sub>**Recorded sessions**: search by user, host or target, and **Replay** one like a video.</sub>

![Pinned host keys](images/terminal-hostkeys.png)

<sub>**Host keys**: the fingerprint pinned for each host. **Reset** only for a legitimate change, such as a reinstalled server.</sub>

---

← [GitOps](GitOps) · [Home](Home) · [Janus AI Copilot](Janus-AI-Copilot) →
