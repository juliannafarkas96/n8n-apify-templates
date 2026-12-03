# Get one alert that covers Vinted, Grailed and Poshmark for the same search

For resellers and bargain-hunters who want Vinted, Grailed and Poshmark in one Discord channel.

### How it works
1. You set a search once: `keywords`, `brand` and `maxPrice`.
2. On every schedule tick (hourly by default), three Apify actors search Vinted, Grailed and Poshmark in delta mode, so repeat listings never spam the channel.
3. Each result is tagged with its marketplace and merged into one list.
4. Only genuinely new or price-dropped listings are posted to Discord as one combined feed.

### Setup
1. Create ONE Header Auth credential `Apify token` (`Authorization` / `Bearer YOUR_APIFY_TOKEN`) and select it on all three marketplace nodes.
2. Edit `keywords`, `brand` and `maxPrice` in "Set your search".
3. Create a Discord webhook on your channel (Channel settings, Integrations, Webhooks) and add it to "Send to Discord".
4. Activate.

### Customization
`maxPrice` is in each site's own currency (Vinted FR = EUR, Grailed and Poshmark US = USD) and is not converted. Each actor has its own input schema, so add any extra filter to that node's JSON body.

Made by the actors' author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

11 working nodes. Credentials are left empty on purpose.
