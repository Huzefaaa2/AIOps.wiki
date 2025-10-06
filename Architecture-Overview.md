# 🧱 Architecture Overview

> A high-level view of the hyper‑personalized multimodal AIOps agent.

**Architecture Diagram**

![d1](https://github.com/user-attachments/assets/e64f24c7-75f9-487f-a02a-97169eaa644e)

**Layers**
- **Multimodal Ingestion** — Logs (Log Analytics), Metrics (App Insights), Docs/Runbooks (Blob/AI Search), Screenshots (Vision), Voice (Speech‑to‑Text)
- **Reasoning Core** — Azure OpenAI (LLM orchestrator with tool/function calls)
- **Knowledge & Memory (RAG)** — Azure Cognitive Search + Past incidents/config snapshots
- **Action Layer** — Azure Functions, Logic Apps, Runbooks, ARM/ITSM APIs
- **Governance** — RBAC, Managed Identity, Human Approval Gate, Audit/Telemetry

**Data Flow**
1. Alert or user query triggers the agent.
2. Fetch recent telemetry via **KQL**.
3. Retrieve related runbooks/incidents via **RAG**.
4. LLM plans steps and safe actions (function calls).
5. Guardrails check → remediation executed or escalated.
6. RCA + status posted to **Microsoft Teams**.