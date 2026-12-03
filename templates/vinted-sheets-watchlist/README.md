# Track a Vinted search and log price drops to Google Sheets

1. Add your Apify API token as a **Header Auth** credential on the "Get Vinted price changes" node (name: `Authorization`, value: `Bearer YOUR_APIFY_TOKEN`).
2. Edit "Set your search" below with your own search + price range.
3. Add your Google Sheets credential on "Log to Sheets" and point it at your sheet.
4. Activate the workflow.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

5 working nodes. Credentials are left empty on purpose.
