# Get a Discord alert when a tracked YouTube channel's subscribers jump or it posts

1. Add your Apify API token as a **Header Auth** credential on "Get channel stats" (name `Authorization`, value `Bearer YOUR_APIFY_TOKEN`).
2. Create a **Data table** named `YouTube channel tracker` (Overview -> Data tables -> New) with 3 columns: `channelId` (string), `subscriberCount` (number), `lastVideoId` (string). This is the workflow's memory of each channel's last-seen stats.
3. Add your Discord webhook credential on "Alert Discord".
4. Activate the workflow (hourly by default, editable on the Schedule Trigger).

First run has nothing to compare against, so every tracked channel alerts once to set the baseline — from the second run on, you only hear about real changes.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

7 working nodes. Credentials are left empty on purpose.
