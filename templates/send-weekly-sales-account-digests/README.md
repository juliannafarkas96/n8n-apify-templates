# Send weekly sales account digests with Apify, OpenAI, Slack and Gmail

> **Beta:** the Code nodes were tested with sample data, but this workflow has not yet been run end to end against live Apify actors and Google Sheets.

**For:** sales, partnerships and competitive-intel teams tracking a named account list.

### How it works
1. Reads your accounts from a Google Sheet (a `domain` column; `company`, `owner` and `priority` are optional).
2. Three Apify actors run once for the whole list: open roles (new and closed since last run), ads on Google, LinkedIn and Meta, and website tech stack. Last week's snapshot is read from a second tab.
3. A Code node compares this week with last week and gives every account a 0-100 heat score.
4. HOT accounts get an AI "why now" note in Slack, WATCH accounts go to a follow-up tab, quiet ones are skipped.
5. One AI digest goes to Slack and Gmail, and this week's snapshot is saved.

### Setup
1. Create ONE **Header Auth** credential named `Apify token` (Name `Authorization`, Value `Bearer YOUR_APIFY_TOKEN`, from console.apify.com/settings/integrations).
2. Make a Google Sheet with tabs `Accounts`, `Snapshots` and `Follow-ups` (column headers are in the notes under each Sheets node) and pick it in all four Sheets nodes.
3. Add your OpenAI key to both model nodes, Slack to both Slack nodes and a recipient to Gmail, or delete what you do not use.
4. Run once: week 1 saves a baseline, alerts start in week 2.

### Customization
Edit HOT, WATCH and the point weights at the top of the compare Code node. Cost is about $0.003 per account per week.

Made by the actors' author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

25 working nodes including an AI step. Credentials are left empty on purpose.
