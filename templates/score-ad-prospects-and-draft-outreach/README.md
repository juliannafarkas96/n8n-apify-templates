# Score ad prospects and draft outreach with Apify, Google Sheets and OpenAI

**For:** paid-media and growth agencies doing outbound.

### How it works
1. Reads a Google Sheet of company domains (a `domain` column; `company` is optional).
2. Four Apify actors run once for the whole list: ads on Google, LinkedIn, Meta, Microsoft and Snapchat; LinkedIn ad count and ad types; website tags and pixels; open marketing roles.
3. A Code node scores every company 0-100 with weights you can edit.
4. OpenAI writes a 3-sentence opener that names the gap.
5. Scores go back to the sheet, the top 5 go to Slack, and a weekly check alerts you when a company starts or stops advertising.

### Setup
1. Create ONE **Header Auth** credential named `Apify token` (Name `Authorization`, Value `Bearer YOUR_APIFY_TOKEN`, from console.apify.com/settings/integrations). All four HTTP nodes use it.
2. Add Google Sheets credentials to **Read company domains** and **Write the scores back**, both on the same tab.
3. Add your OpenAI key to **OpenAI Chat Model**, or swap in any chat model.
4. Add Slack credentials and a channel to both Slack nodes, or delete them.
5. Test with 5 rows before the Monday schedule runs on 500.

### Customization
Edit the weights on line 5 of the score Code node. Add a Meta token (`metaAccessToken`) in *Check ads on every platform* to switch Meta on. Cost: about $4.25 per 100 domains found; a miss is free.

Made by the actors' author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

22 working nodes including an AI step. Credentials are left empty on purpose.
