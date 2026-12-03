# Find underpriced used cars on AutoScout24 with price history, AI risk checks and Telegram alerts

For car buyers and small dealers tracking specific make, model and year searches.

### How it works
1. Every 30 minutes, reads your active searches from a Google Sheet and asks AutoScout24 for cars that are new or dropped in price (watchlist mode, so nothing is billed twice).
2. Every car is logged to a `History` tab. A Code node computes the 60-day median for the same model and year band, plus a mileage-adjusted deal score.
3. An optional AI step flags accident, import or likely-scam titles, which never reach you.
4. 30%+ below median: instant Telegram alert with photo. 10-29% below: queued for one 8am digest.
5. Three empty or failed runs in a row: one Telegram warning, and the row is marked in the Sheet.

### Setup
1. Create ONE Header Auth credential `Apify token` (`Authorization` / `Bearer YOUR_APIFY_TOKEN`) on "Search AutoScout24 (delta mode)".
2. Make a Google Sheet with tabs `Searches` (make, model, yearFrom, yearTo, maxMileage, maxPrice, country, telegramChatId, active, failCount, status), `History` and `Digest` (headers in the template description). Select it on all five Sheets nodes.
3. Create a Telegram bot with @BotFather, add the credential to the three Telegram nodes, and put your chat id in each search row.
4. Optional: add an OpenAI key for the risk check.
5. Activate.

### Customization
Change the HOT/GOOD thresholds in "Route by deal score" or the year band in the median Code node. A quiet run costs only the start fee.

Made by the actor's author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

23 working nodes including an AI step. Credentials are left empty on purpose.
