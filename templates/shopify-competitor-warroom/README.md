# Weekly competitor war room for your Shopify brand: catalog, ads and followers

For ecommerce brands that want one Monday email on what up to 5 competitors changed.

### How it works
1. Reads your competitor list (Shopify domain, TikTok handle, X handle) and last week's numbers from a Google Sheet.
2. Four Apify actors run in parallel: Shopify catalog changes (delta mode), ads started or stopped, TikTok followers, X followers.
3. A Code node builds one dossier per competitor. An AI writes a short brief with 3 actions for your brand, using only numbers from the dossier.
4. One HTML email goes out, briefs are archived, and this week's numbers are saved for next Monday.

### Setup
1. Create ONE Header Auth credential `Apify token` (`Authorization` / `Bearer YOUR_APIFY_TOKEN`) and select it on the four HTTP Request nodes.
2. Make a Google Sheet with tabs `History` (date, competitor, tiktokFollowers, xFollowers, adsPlatforms, shopifyChanges) and `Briefs` (date, competitor, brief). Select it on all three Sheets nodes.
3. In "Your competitors", write one line each: `shopify-domain | tiktok-handle | x-handle`.
4. Add your OpenAI key (or swap in Gemini, which has a free tier) and your address in "Email the war room brief".
5. Activate. The first run saves a baseline and reports no catalog changes.

### Customization
`productsPerStore` and `minPriceChangePct` in the Shopify node control cost. About $0.12-$0.40 per weekly run for 5 competitors.

Made by the actors' author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

16 working nodes including an AI step. Credentials are left empty on purpose.
