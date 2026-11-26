# Settings

*Administration* — Environments, AI, and backup and restore of the configuration.

![Settings, General](images/settings-general.png)

<sub>**General**: the list of environments (label, colour, order, hosts using it), the state of the agents and the version and health of the system.</sub>

### AI providers

![Adding an AI provider](images/settings-add-provider.png)

<sub>**Add provider** opens a gallery of the supported providers with their address already filled in: Groq, OpenRouter, NVIDIA, Cloudflare, Mistral, Cerebras, Hugging Face, Gemini, Ollama, a local engine and any OpenAI-compatible endpoint. Add as many as you like, even two accounts of the same provider.</sub>

![A configured provider](images/settings-ai-providers.png)

<sub>A provider holds one or more keys (sealed in the vault; the last four characters are shown), reads its models, and **Test** checks that a model answers and calls tools. Only a tested model can be used.</sub>

A tested model has **Use this**: it becomes the first choice of the `default` route and what answered before stays behind it as a fallback.

### Routes, models and tools

![Routes and fallback](images/settings-routes.png)

<sub>A **route** is an ordered list of models: the first that works answers, and when it fails (limit reached, outage, timeout, bad key, model gone) the next one does, while the failing one rests. `default` serves the Copilot, Operate and the code generator; `review` the second opinion. Health and usage — calls, fallbacks, tokens, latency — are below.</sub>

![Which models answer](images/settings-ai-models.png)

<sub>Pick the **main model** and the **second-opinion model** from the tested models of your providers; the choice is saved as the first entry of the `default` and `review` routes. The lower part holds the single endpoint of the `JANUS_AI_*` variables, used until a route has a model, and the switches for the Copilot's tools.</sub>

### Backup & restore

![Export and import](images/settings-backup.png)

<sub>**Export** writes one JSON file with the sections you tick; **Import** reads one back, with a preview first.</sub>

- **Export** (`config.export`): environments, credentials, hosts (tags, capabilities, services, parent), groups, your check templates, checks, the SNMP OID catalog, notification channels and rules, shared snippets, workflows and AI providers with models and routes. Ids are written as **names**, so the file moves between installations.
- **Secrets** (credential values, notification secrets, AI keys) are included only if you ask, which needs `credentials.reveal`. They are encrypted in the file with a **passphrase of at least 12 characters** (scrypt + AES-256-GCM). The passphrase is not stored: keep it.
- **Import** (`config.import`): choose the file and press **Preview** — the whole import runs and is rolled back, so nothing is changed and nothing reaches the vault. Then apply it. Existing items are left alone or overwritten as you choose, and one failing item does not stop the others.
- Not included: users and roles (they come from the directory), the audit log, metrics, agents, GitOps stacks, Ansible sources, downtimes and discovery.

---

← [Archive](Archive) · [Home](Home) · [My account and two-factor authentication](My-account-and-two-factor-authentication) →
