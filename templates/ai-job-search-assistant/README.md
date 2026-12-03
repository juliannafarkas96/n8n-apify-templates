# AI job-search assistant: daily LinkedIn + ATS matches scored against your CV

For job seekers who know their titles, locations and dream companies but not the time to re-check career pages every day.

### How it works
1. You set your CV text, target titles, locations, remote preference, salary floor and dream companies once, in "Your profile & job targets".
2. Daily, LinkedIn's public guest search and your dream companies' career boards (Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Personio) are read in delta mode, so you only see postings you haven't seen.
3. Results are normalised and filtered against your location, remote and salary preferences.
4. New jobs are scored 0-100 against your CV by an AI step, with matching and missing skills.
5. Every new job is logged to a Google Sheet tracker. Jobs scoring 70+ go into one daily email, best first. Failed searches become rows in an `Errors` tab.

### Setup
1. Create ONE Header Auth credential `Apify token` (`Authorization` / `Bearer YOUR_APIFY_TOKEN`) and select it on "Search LinkedIn jobs" and "Search dream companies (ATS)".
2. Fill in "Your profile & job targets".
3. Make a Google Sheet with tabs `Jobs` (columns in the template description) and `Errors` (message, checkedAt), and select it on every Sheets node.
4. Add your OpenAI key to enable scoring. Without it every job scores 0 and nothing reaches the digest.
5. Connect Gmail on "Send daily digest" and set `digestEmail`.

### Customization
Change the 70-point threshold in "Keep strong matches only". No LinkedIn login is needed, and a quiet day costs only the start fees.

Made by the actors' author.

## Import it

1. Download [`workflow.json`](workflow.json).
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Add your credentials where the nodes ask for them, then follow the setup steps above.

20 working nodes including an AI step. Credentials are left empty on purpose.
