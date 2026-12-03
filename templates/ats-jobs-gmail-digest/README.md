# Get a daily email digest of new jobs across Greenhouse, Lever, Ashby and Workable

1. Add your Apify API token as a **Header Auth** credential on "Search jobs" (name: `Authorization`, value: `Bearer YOUR_APIFY_TOKEN`). Get a token at apify.com/account/integrations.
2. Edit "Set your search" with your own companies, keywords and the email address to send the digest to.
3. Add your Gmail credential on "Send digest".
4. Activate the workflow — it runs daily at 8am by default (adjustable on the Schedule Trigger).

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

6 working nodes. Credentials are left empty on purpose.
