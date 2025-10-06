# 💬 Teams RCA Integration

The agent posts **Adaptive Cards** to Teams with RCA summary, actions taken, and evidence links.

**Template**
- See `teams_rca_card_template.json` in the repo for a complete card.

**Setup**
1. Create a Teams **Incoming Webhook** in your target channel.
2. Save the URL as `TEAMS_WEBHOOK_URL` in Function App settings.
3. Ensure your Function App has outbound access to Teams endpoints.
