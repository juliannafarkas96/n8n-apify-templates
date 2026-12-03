# Reseller arbitrage finder: buy on Vinted, sell on Grailed / Poshmark / 1stDibs

For resellers who want an alert only when the profit clears their threshold.

### How it works
1. Every 30 minutes, reads your targets (brand, keywords, max buy price) from Google Sheets.
2. Finds genuinely new or price-dropped Vinted listings (watchlist mode, so no repeats).
3. Looks up sold comps on Grailed and Poshmark, plus asking prices on 1stDibs for furniture rows.
4. A Code node takes the median comp and the profit after fees and shipping. An optional AI step judges "same item?" only for messy titles.
5. Telegram alerts you with photo, buy link, comps and profit. Every candidate is logged.

### Setup
1. Create ONE Header Auth credential `Apify token` (`Authorization` / `Bearer YOUR_APIFY_TOKEN`) and select it on the four marketplace nodes.
2. Make a Google Sheet with tabs `Targets` (brand, keywords, maxBuyPrice, type = fashion or furniture) and an empty `Deals`. Select it on "Read target items" and "Log every deal".
3. Create a Telegram bot with @BotFather, add its credential to "Alert on Telegram" and replace `YOUR_CHAT_ID`.
4. Set your fees, shipping and thresholds in "Fees & thresholds".
5. Optional: add an OpenAI key. With `maxAiChecksPerRun` at 0 the AI never runs.

### Customization
`maxNewPerTarget` and `maxComps` cap cost. A run with new listings costs about $0.07 per target; quiet runs cost $0.00005. The first run per target is silent.

Made by the actors' author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

20 working nodes including an AI step. Credentials are left empty on purpose.
