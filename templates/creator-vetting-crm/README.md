# Cross-platform creator vetting and scoring CRM

For brands and agencies deciding whether to book an influencer.

### How it works
1. Reads your creator roster from Airtable (one row per creator, one handle per platform).
2. Four Apify actors look up TikTok, X, YouTube and Instagram, one batched call each. No logins, and you pay only for handles found.
3. A Code node computes total reach, engagement where the data allows, weekly growth and red flags, then a fixed 0-100 score.
4. An AI writes a fit summary against your brand brief, using only the computed numbers.
5. Scores go back onto the Airtable row. Slack pings you when a creator grows faster than your threshold.

### Setup
1. Create ONE Header Auth credential `Apify token` (`Authorization` / `Bearer YOUR_APIFY_TOKEN`) and select it on the four HTTP Request nodes.
2. In Airtable add the columns `name`, `tiktok`, `x`, `youtube`, `instagram`, plus the write-back columns listed in the template description. Add your Airtable credential to both Airtable nodes.
3. Write your brief in "Brand brief" and set `growthAlertPct` and `postsPerCreator`.
4. Add your OpenAI key (or swap in Gemini) and pick the Slack channel.
5. Activate. It runs Mondays at 07:00, and the first run is the baseline.

### Customization
Instagram posts dominate the cost at $0.014 each, so lower `postsPerCreator` to save. About $9.75 a month for 25 creators checked weekly.

Made by the actors' author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

20 working nodes including an AI step. Credentials are left empty on purpose.
