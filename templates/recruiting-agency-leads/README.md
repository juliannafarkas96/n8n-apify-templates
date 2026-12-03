# Recruiting agency lead finder: who's newly hiring in the roles you place

For recruitment and staffing agencies doing outbound.

### How it works
1. Reads target company domains and role families (for example engineering, sales) from Google Sheets.
2. Company Hiring Signals checks who is newly hiring, in watchlist mode.
3. A Code node keeps roles matching each company's role families and scores urgency 0-100.
4. LinkedIn Company Lookup adds size and headquarters, best effort. An LLM writes a short pitch naming the exact open roles.
5. Leads go to a `Leads` sheet sorted by urgency, the top 5 go to Slack, and a monthly run flags companies that stopped hiring.

### Setup
1. Create ONE Header Auth credential `Apify token` (`Authorization` / `Bearer YOUR_APIFY_TOKEN`) and select it on the three Apify HTTP nodes.
2. Make a Google Sheet with tabs `Targets` (domain, roleFamilies, active) and `Leads` (header row only). Select it on all four Sheets nodes.
3. Add your OpenAI key, or swap in any chat model. Without one the pitch falls back to a plain summary.
4. Add Slack credentials and a channel to both Slack nodes.
5. Test with 2-3 rows before the Monday run.

### Customization
Edit the urgency weights in the matching Code node. LinkedIn matching is a guess from the domain, so check the returned `website`. About $1.06 a week for 50 targets.

Made by the actors' author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

23 working nodes including an AI step. Credentials are left empty on purpose.
