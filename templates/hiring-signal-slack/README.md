# Get a Slack alert when a target company posts new jobs

1. Add your Apify API token as a **Header Auth** credential on the "Check for new job posts" node (name: `Authorization`, value: `Bearer YOUR_APIFY_TOKEN`).
2. Edit "Set target companies" below with the companies you want to watch.
3. Add your Slack credential on the "Alert Slack" node and pick a channel.
4. Activate the workflow.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

5 working nodes. Credentials are left empty on purpose.
