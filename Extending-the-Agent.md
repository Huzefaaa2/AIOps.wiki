# 🧩 Extending the Agent

**New data sources**
- Add gatherers for Datadog, Dynatrace, Splunk via Functions or Logic Apps.
- Normalize to a common schema before prompting the LLM.

**New actions**
- Implement a new remediation Function (HTTP) and add to allow‑list.
- Example: `restart_service`, `purge_cache`, `scale_out`.

**Reasoning improvements**
- Fine‑tune prompts for your topology and SLAs.
- Store successful playbooks and retrieve via RAG.

**Ticketing**
- Add ServiceNow/Jira actions via Logic Apps connectors or direct APIs.
