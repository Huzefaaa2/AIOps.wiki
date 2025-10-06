# ⚙️ Configuration & Environment Variables

| Variable | Purpose |
|---|---|
| `OPENAI_ENDPOINT` | Azure OpenAI endpoint (https://<resource>.openai.azure.com) |
| `OPENAI_API_KEY` | API key for Azure OpenAI |
| `OPENAI_DEPLOYMENT` | Deployment name (gpt-4 / gpt-4o) |
| `SEARCH_ENDPOINT` | Azure Cognitive Search endpoint |
| `SEARCH_INDEX` | Name of the search/vector index |
| `SEARCH_API_KEY` | Admin/query key for Search |
| `LOG_ANALYTICS_WORKSPACE_ID` | Workspace to run KQL against |
| `TEAMS_WEBHOOK_URL` | MS Teams incoming webhook for RCA posts |
| `REMEDIATION_URL` | Endpoint for safe remediation (Function/Logic App) |
| `REMEDIATION_KEY` | Auth key/secret for remediation endpoint |

**Best practices**
- Use **Key Vault** references in Function App settings.
- Separate **dev/test/prod** indexes and workspaces.
- Gate high‑risk actions behind **Human Approval**.
