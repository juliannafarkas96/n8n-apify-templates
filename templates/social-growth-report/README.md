# Weekly AI report on your tracked YouTube, TikTok and Instagram accounts' growth

For creators and social teams who want one message a week instead of three dashboards.

### How it works
1. Every Monday at 08:00, reads the accounts you track on all three platforms.
2. Three Apify actors fetch YouTube, TikTok and Instagram stats in parallel. You are charged only for accounts found.
3. An AI writes one short report: current counts, what each account posted and what stood out.
4. The report goes to Slack, email or both.

### Setup
1. Create ONE Header Auth credential `Apify token` (`Authorization` / `Bearer YOUR_APIFY_TOKEN`) and select it on all three HTTP Request nodes.
2. In "Set accounts to track", list one account per line per platform (YouTube `@MrBeast`, TikTok `khaby.lame`, Instagram `natgeo`).
3. Add your OpenAI key to "OpenAI Chat Model", or swap in Google Gemini (free tier).
4. Keep Slack, Gmail or both, and delete the other.
5. Activate. Change the schedule on the trigger if you like.

### Customization
`postsPerAccount` caps Instagram posts read per account and is your budget dial: 3 is plenty. To skip a platform, delete its HTTP node and reduce the merge to 2 inputs.

Made by the actors' author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

11 working nodes including an AI step. Credentials are left empty on purpose.
