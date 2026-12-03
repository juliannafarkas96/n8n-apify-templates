# Check which companies run Google, LinkedIn and Meta ads from a Google Sheet

### Setup
1. Add your Apify API token as a **Header Auth** credential on the "Check ad presence" node — header name `Authorization`, value `Bearer <your Apify token>`. Get a token at apify.com/account/integrations.
2. Connect your own Google Sheets account on both Sheets nodes.
3. Point "Read domains" and "Write results" at your sheet.
4. Run it manually, or add a Schedule Trigger before "Read domains" to check weekly.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

5 working nodes. Credentials are left empty on purpose.
