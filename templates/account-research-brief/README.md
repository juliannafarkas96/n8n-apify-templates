# AI account-research brief: hiring, ads, tech stack and registry in one paragraph

For sales reps who want one paragraph on a company before they dial.

### How it works
1. Enter a company domain (and optionally a registry identifier) in the form.
2. Four Apify actors run in parallel: hiring signals, ads presence, tech stack and company registry. A lookup that finds nothing costs nothing.
3. The results are bundled and an AI agent writes a short brief covering hiring, ads, stack and registry status.
4. The brief goes to Slack and to a Google Sheet.

### Setup
1. Create ONE Header Auth credential `Apify token` (`Authorization` / `Bearer YOUR_APIFY_TOKEN`) and select it on all four HTTP Request nodes.
2. Add your OpenAI key to "OpenAI Chat Model", or swap in Google Gemini (free tier).
3. Pick ONE output and delete the other. Slack needs a credential and a channel; Google Sheets needs a spreadsheet with the columns `domain`, `brief`, `date`.
4. The registry field is optional. Leave it blank and the brief says the registry check was not run. It takes an LEI, ticker, EU VAT number or Norwegian, Finnish or French org number, never a domain.

### Customization
Edit the system prompt in "Write the account brief" to change what the brief focuses on.

Made by the actors' author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

11 working nodes including an AI step. Credentials are left empty on purpose.
