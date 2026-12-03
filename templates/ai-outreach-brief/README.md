# Find a contact and write a cold-email opener from a real hiring signal

For sales reps and founders doing outbound.

### How it works
1. Enter a company domain in the form.
2. Three Apify actors run in parallel: website contacts, the company's email format and a recent hiring signal. A lookup that finds nothing is free.
3. An AI agent picks the best contact it can find, completes the address from the company's email format and drafts a 2-3 sentence opener anchored on a real, recent job posting.
4. The result goes to Slack or a Google Sheet.

The agent invents nothing: every name, address, title and number must come from the scraped data, and it returns an empty field plus a reason when it finds nothing.

### Setup
1. Create ONE Header Auth credential `Apify token` (`Authorization` / `Bearer YOUR_APIFY_TOKEN`) and select it on all three HTTP Request nodes.
2. Add your OpenAI key to "OpenAI Chat Model", or swap in Google Gemini (free AI Studio key).
3. Pick ONE output and delete the other. Slack needs a credential and a channel; Sheets needs the header row `contact name | email | opener | source domain`.

### Check before you send
An inferred address (`emailIsInferred: true`) is an educated guess from the company's format, not a verified mailbox. These actors never probe mailboxes, so read the opener and check the contact first.

Made by the actors' author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

10 working nodes including an AI step. Credentials are left empty on purpose.
