# Ask an AI assistant to research a company using our Apify actors (chat interface)

Open the chat, type *"what is shopify.com built on, and who do I email there?"*, and the agent runs the Apify actors it needs and answers from what they returned.

It can look up a domain's registration and DNS, its mail provider and TLS history, whether it has a public job board and how many roles are open, the technologies detectable on its homepage, and the contact details the company publishes on its own site.

**The three actors it can call:**
- [Company Domain Enrichment](https://apify.com/accountable_eel/company-domain-enrichment)
- [Tech Stack Lookup](https://apify.com/accountable_eel/tech-stack-lookup)
- [Website Contact Extractor](https://apify.com/accountable_eel/website-contact-extractor)

All three are pay-per-result: a lookup that finds nothing costs nothing.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

5 working nodes including an AI step. Credentials are left empty on purpose.
