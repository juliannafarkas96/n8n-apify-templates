# Find underpriced Vinted deals with price history, AI red-flag checks and Discord alerts

For resellers and bargain-hunters who want only the Vinted listings that are genuinely cheap, not every new one.

### How it works
1. Every 15 minutes, reads your active searches from Google Sheets and calls Apify's Vinted scraper in delta mode: only new or price-dropped listings, never billed twice.
2. Logs every listing to a History tab, then computes each search's 14-day median price and a deal score.
3. An optional OpenAI check drops fakes, replicas, damaged or mis-sized listings.
4. 30%+ below median: instant Discord alert with photo. 10-29% below: queued for one 8am digest.
5. Three failed or empty runs in a row: one Discord warning, and the row is marked in the Sheet.

### Setup
1. Create an Apify API token, then a Header Auth credential (`Authorization` / `Bearer YOUR_TOKEN`) on "Search Vinted (delta mode)".
2. Create a Google Sheet with tabs `Searches` (searchInput, country, maxPrice, conditions, brands, discordWebhook, active, failCount, status), `History` and `Digest` (headers in the template description). Select it on every Google Sheets node.
3. Paste a Discord channel webhook URL into each search row.
4. Optional: add an OpenAI credential to enable the red-flag check.
5. Activate the workflow.

### Customization
Change the HOT/GOOD thresholds in "Route by deal score", or turn on `includeDetails` for seller ratings.

Cost: about $0.0023 per listing found with the [Vinted Scraper](https://apify.com/accountable_eel/vinted-listing-lookup); quiet runs cost only the $0.00005 start fee. Made by the actor's author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

23 working nodes including an AI step. Credentials are left empty on purpose.
