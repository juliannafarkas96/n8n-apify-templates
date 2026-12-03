# Enrich and score a list of company domains, then push qualified leads to your CRM

For sales and RevOps teams with a list of target domains.

### How it works
1. Reads company domains from a Google Sheet (a `domain` column).
2. Three Apify actors answer for every domain: company data (registry, DNS, tech stack), hiring signals and ads presence. A miss is free.
3. A Code node adds the answers into a 0-4 lead score. No AI key is needed.
4. Leads at or above the threshold create a HubSpot or Airtable record. The rest go to a "watch later" tab.

### Setup
1. Create ONE Header Auth credential `Apify token` (`Authorization` / `Bearer YOUR_APIFY_TOKEN`) and select it on the three actor nodes.
2. Add your Google Sheets credential to "Read domains" and "Log the rest to watch later".
3. Keep HubSpot or Airtable and delete the other, or every lead is written twice. HubSpot needs the custom company properties `lead_score`, `lead_signals`, `open_roles`, `ad_platforms` and `tech_stack`. Airtable needs matching fields.
4. Press Test workflow, then swap the manual trigger for a schedule.

### Customization
Change `const THRESHOLD = 2` on line 1 of "Score the lead" (0-4). Keep "Hide rows with no result" off, because answers are paired by row. A fully enriched domain costs about $0.05. Add a Meta token to switch Meta ads on.

Made by the actors' author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

12 working nodes. Credentials are left empty on purpose.
