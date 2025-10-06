# 🧰 FAQ & Troubleshooting

**Teams card not delivered?**  
Check `TEAMS_WEBHOOK_URL`, channel policies, and Function outbound networking.

**OpenAI returns 401/403**  
Ensure correct endpoint/region and key. Verify the deployment name.

**Function timeouts**  
Move long tasks to Durable Functions or increase timeout in `host.json`.

**Observability**  
Enable Application Insights; query requests/traces for `aiops-agent`.
