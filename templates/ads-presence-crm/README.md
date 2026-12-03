# Check if a new CRM lead runs paid ads (buying-intent signal)

This Webhook node gives you a URL. Point your CRM's new-lead automation at it:

**HubSpot:** Automation -> Workflow -> enrollment trigger "Contact is created" (or "Company is created") -> add a Webhook action, paste this URL. HubSpot sends `{ "properties": { "website": "..." } }`.

**Airtable:** open your base -> Automations -> trigger "When record created" on your Leads table -> action "Send webhook", paste this URL, include your domain field (e.g. `Website`) in the payload. Airtable sends whatever fields you map, e.g. `{ "Website": "..." }`.

The next node reads either shape — adjust the field name there if your CRM uses something else.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

6 working nodes. Credentials are left empty on purpose.
