# n8n workflow templates for Apify actors

Ready-to-import [n8n](https://n8n.io) workflows built on Apify actors I maintain ([apify.com/accountable_eel](https://apify.com/accountable_eel)). Each folder has a `workflow.json` to import and a README with setup steps.

**You need:** an n8n instance (cloud or self-hosted) and an [Apify](https://apify.com) account. The actors are pay-per-result: you pay Apify per row returned. Credentials are never included: add your own after import.

## Sales and lead generation

| Template | Nodes | AI |
|---|---|---|
| [Score ad prospects and draft outreach with Apify, Google Sheets and OpenAI](templates/score-ad-prospects-and-draft-outreach/) | 22 | yes |
| [Send weekly sales account digests with Apify, OpenAI, Slack and Gmail](templates/send-weekly-sales-account-digests/) | 25 | yes |
| [Enrich and score a list of company domains, then push qualified leads to your CRM](templates/lead-enrichment-score-crm/) | 12 |  |
| [AI account-research brief: hiring, ads, tech stack and registry in one paragraph](templates/account-research-brief/) | 11 | yes |
| [Find a contact and write a cold-email opener from a real hiring signal](templates/ai-outreach-brief/) | 10 | yes |
| [Check if a new CRM lead runs paid ads (buying-intent signal)](templates/ads-presence-crm/) | 6 |  |
| [Check which companies run Google, LinkedIn and Meta ads from a Google Sheet](templates/ads-presence-sheets/) | 5 |  |
| [Enrich a new HubSpot company with registry, DNS and tech data](templates/company-enrichment-hubspot/) | 4 |  |
| [Get a Slack alert when a target company posts new jobs](templates/hiring-signal-slack/) | 5 |  |
| [Ask an AI assistant to research a company using our Apify actors (chat interface)](templates/mcp-company-research-chat/) | 5 | yes |

## Recruiting and job search

| Template | Nodes | AI |
|---|---|---|
| [Recruiting agency lead finder: who's newly hiring in the roles you place](templates/recruiting-agency-leads/) | 23 | yes |
| [AI job-search assistant: daily LinkedIn + ATS matches scored against your CV](templates/ai-job-search-assistant/) | 20 | yes |
| [Get a daily email digest of new jobs across Greenhouse, Lever, Ashby and Workable](templates/ats-jobs-gmail-digest/) | 6 |  |
| [Track new LinkedIn job postings by keyword to Google Sheets (no login needed)](templates/linkedin-jobs-sheets/) | 6 |  |

## E-commerce, resale and cars

| Template | Nodes | AI |
|---|---|---|
| [Reseller arbitrage finder: buy on Vinted, sell on Grailed / Poshmark / 1stDibs](templates/reseller-arbitrage-finder/) | 20 | yes |
| [Weekly competitor war room for your Shopify brand: catalog, ads and followers](templates/shopify-competitor-warroom/) | 16 | yes |
| [Find underpriced Vinted deals with price history, AI red-flag checks and Discord alerts](templates/vinted-discord-alerts/) | 23 | yes |
| [Find underpriced used cars on AutoScout24 with price history, AI risk checks and Telegram alerts](templates/used-car-deal-finder/) | 23 | yes |
| [Get one alert that covers Vinted, Grailed and Poshmark for the same search](templates/multi-marketplace-watch-discord/) | 11 |  |
| [Track a competitor's Shopify store for new or changed products in Google Sheets](templates/shopify-catalog-sheets/) | 6 |  |
| [Get a Telegram alert when a tracked AutoScout24 search has a new or price-dropped listing](templates/autoscout24-telegram-alerts/) | 5 |  |
| [Track a Vinted search and log price drops to Google Sheets](templates/vinted-sheets-watchlist/) | 5 |  |

## Creators and social media

| Template | Nodes | AI |
|---|---|---|
| [Cross-platform creator vetting and scoring CRM](templates/creator-vetting-crm/) | 20 | yes |
| [Weekly AI report on your tracked YouTube, TikTok and Instagram accounts' growth](templates/social-growth-report/) | 11 | yes |
| [Get a Discord alert when a tracked YouTube channel's subscribers jump or it posts](templates/youtube-tracker-discord/) | 7 |  |
| [Track a roster of TikTok creators' follower counts in Airtable](templates/tiktok-tracker-airtable/) | 6 |  |

## How to import

Open a template folder, download `workflow.json`, and in n8n choose **Workflows → Import from File**. Then open each node that shows a credential warning and connect your own account.

## License

MIT. See [LICENSE](LICENSE).
