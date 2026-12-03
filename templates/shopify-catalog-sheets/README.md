# Track a competitor's Shopify store for new or changed products in Google Sheets

1. Add your Apify API token as a **Header Auth** credential on "Get catalog" (name: `Authorization`, value: `Bearer YOUR_APIFY_TOKEN`). Get a token at apify.com/account/integrations.
2. Edit "Set store to watch" with the competitor's store domain.
3. Connect your own Google Sheets account on both "Read last known catalog" and "Log changes".
4. Create a sheet with header row: `handle, product, price, old_price, available, change_type, last_checked` and point both Sheets nodes at it.
5. Activate the workflow.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

6 working nodes. Credentials are left empty on purpose.
