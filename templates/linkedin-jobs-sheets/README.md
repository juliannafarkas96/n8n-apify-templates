# Track new LinkedIn job postings by keyword to Google Sheets (no login needed)

1. Add your Apify API token as a **Header Auth** credential on "Search LinkedIn jobs" (name: `Authorization`, value: `Bearer YOUR_APIFY_TOKEN`). Get a token at apify.com/account/integrations.
2. Connect your own Google Sheets account on both Sheets nodes.
3. Create a sheet with a header row: `jobId, title, company, location, url, postedDate`.
4. Point "Read seen job ids" and "Append new jobs" at that sheet.
5. Edit "Set your search" with your own keywords and location.
6. Activate the workflow.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

6 working nodes. Credentials are left empty on purpose.
