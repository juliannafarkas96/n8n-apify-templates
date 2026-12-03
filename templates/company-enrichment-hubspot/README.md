# Enrich a new HubSpot company with registry, DNS and tech data

1. Add your Apify API token as a **Header Auth** credential on "Enrich company" (name: `Authorization`, value: `Bearer YOUR_APIFY_TOKEN`).
2. Add your HubSpot credential on "Update HubSpot".
3. In HubSpot, create the custom company properties listed on the "Update HubSpot" note (or rename the ones in that node to match properties you already have).
4. Point this workflow's webhook URL at a HubSpot workflow with a "Trigger a webhook" action, firing on company creation.
5. Activate.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

4 working nodes. Credentials are left empty on purpose.
