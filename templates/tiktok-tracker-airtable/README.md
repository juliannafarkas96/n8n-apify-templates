# Track a roster of TikTok creators' follower counts in Airtable

Reads a roster of TikTok handles from an Airtable table on a schedule, looks up each creator's current follower count, likes and video count, and writes the fresh numbers back onto the matching row — a living creator-tracking sheet, no copy-paste.

Powered by the [TikTok Profile Scraper: Followers Count, Bio & Stats](https://apify.com/accountable_eel/tiktok-profile-lookup) Apify actor.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

6 working nodes. Credentials are left empty on purpose.
