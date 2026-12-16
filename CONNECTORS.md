# Connectors and tools

Everything the marketing skills can use, what it costs, how to set it up and what it can read or change. All of it is free. Tools from the marketing plugin that need a paid account (Ahrefs, Similarweb, Supermetrics, HubSpot, Klaviyo, Amplitude) are optional: the skills use them only if the team already has an account, and nothing depends on them.

Checked 16 December 2026 against each tool's own pages. Prices and setup steps change, so follow the link before relying on a detail.

## Quick view

| Tool | What it's for | Cost | Connects by | Can it change things? | Skills |
| --- | --- | --- | --- | --- | --- |
| [Google Ads MCP](#google-ads-mcp) | Reading accounts: campaigns, search terms, auction insights, spend | Free | Local server (Python), Google sign-in | Some: negatives, labels, assets. Turn off (see below) | audit, search terms, pacing, keywords, competitors, report |
| [Google Analytics MCP](#google-analytics-mcp) | Sessions, key events, revenue by channel | Free | Local server (Python), Google sign-in | No, unless write mode is switched on | report |
| [Search Console MCP](#search-console-mcp) | Organic queries, pages, positions, indexing | Free | Local server (Python), Google sign-in | No by default | SEO wins, keywords, report |
| [Exa](#exa) | Searching the web for competitor pages, offers, news | Free: $10 credit a month, no card | Remote connector | No | competitors |
| [FFmpeg](#ffmpeg) | Resizing, trimming, captioning ad video and images | Free | Command line | Only local files | ad creative |
| [HyperFrames](#hyperframes) | Short motion ads from HTML | Free (Apache-2.0) | Claude Code plugin, renders locally | Only local files | ad creative |
| Meta Ads | Meta accounts, insights, Ad Library | Free | Connected already | **Yes**: campaigns, budgets, ads | audit, pacing, competitors, report |
| Windsor.ai | Cross-channel numbers in one query | Free plan, limited | Connected already | Mostly reads | pacing, report |
| Specwell | Ad formats and limits, campaign plans | Team's account | Connected already | Writes plans in Specwell only, not to ad platforms | keywords, ad creative |
| SearchTheTrend | Competitor ads and creative mix | Team's account | Connected already | No | competitors |
| Canva, Adobe | Designed statics, template edits | Team's account | Connected already | Edits designs in those apps | ad creative |
| Google Drive, Gmail | Budget sheets, briefs; drafting emails | Free | Connected already | Gmail can send; the skills only draft | pacing, report |

**Not included, on purpose:** DataForSEO (needs a $50 minimum top-up), Klint (paid after a one-off free allowance, and built for organic social), Blotato (no free plan, organic posting). If the team later wants paid keyword data, DataForSEO's pay-as-you-go API is the cheapest of the three.

## Before connecting anything

- **Read-only first.** Every connector here can be set up to read only. Start there and only add write access for a specific job.
- **One Google Cloud project for the team's MCP servers**, with only the APIs it needs switched on. Keep the OAuth client file and the saved credentials out of every repo (add them to `.gitignore`) and out of the chat.
- **Client accounts.** Connect through the agency's manager account (MCC or Business Manager) with the access the agency already has. Don't connect a client's own login.
- **Spend and changes stay with a person.** The skills draft changes; a person says yes in the chat before anything is applied to a live account.

---

## Google Ads MCP

Google's own server ([googleads/google-ads-mcp](https://github.com/googleads/google-ads-mcp), Apache-2.0; [setup guide](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server)). Runs on your machine and queries the Google Ads API with GAQL.

**Cost:** free. **Needs:** Python 3.11+, pipx, the gcloud CLI, and a Google Cloud project with the Google Ads API enabled.

**What it can do:**
- Read: `customers_list_accessible_customers`, `search_search` (any report: campaigns, search terms, auction insights, change history), `metadata_get_resource_metadata`.
- Change: negative keywords and shared negative lists, labels, and assets (create, upload video). Each change is validated first and needs a second confirming call. It can't create or pause campaigns, or change budgets or bids.

**Setup:**
1. In Google Cloud, enable the [Google Ads API](https://console.cloud.google.com/apis/library/googleads.googleapis.com) and create an OAuth client of type "Desktop app". Download the JSON.
2. Sign in and save credentials:
   ```
   gcloud auth application-default login --scopes=https://www.googleapis.com/auth/adwords,https://www.googleapis.com/auth/cloud-platform --client-id-file=PATH_TO_CLIENT_SECRET_JSON
   ```
3. Make it read-only. Create a file `google-ads-tools.yaml`:
   ```yaml
   namespaces:
     customers: true
     search: true
     metadata: true
     labels: false
     assets: false
     criteria: false
   ```
4. Add it to Claude Code (one line):
   ```
   claude mcp add google-ads-mcp --scope user -e GOOGLE_CLOUD_PROJECT=PROJECT_ID -e GOOGLE_APPLICATION_CREDENTIALS=PATH_TO_CREDENTIALS_JSON -e GOOGLE_ADS_LOGIN_CUSTOMER_ID=MANAGER_ID_NO_DASHES -e GOOGLE_ADS_MCP_TOOLS_CONFIG=PATH_TO/google-ads-tools.yaml -- pipx run --spec google-ads-mcp==0.0.6 google-ads-mcp
   ```

**Access level:** Google retired developer tokens on 9 September 2026; access now depends on the Cloud project. A new project gets test access only. If calls fail with `CLOUD_PROJECT_NOT_APPROVED_FOR_PRODUCTION`, apply for production access in the Google Ads API Center.

**Risks:** the `adwords` scope can't be limited to read-only on Google's side, so the credentials file could change the account if used by other software. Keep it private. With the tools file above, Claude can only read.

## Google Analytics MCP

Google's own server ([googleanalytics/google-analytics-mcp](https://github.com/googleanalytics/google-analytics-mcp), Apache-2.0, marked experimental).

**Cost:** free. **Needs:** pipx, gcloud, and the Analytics Admin API and Analytics Data API enabled in the Cloud project.

**What it can do:** read account summaries, property details, key events, custom dimensions, and run reports, funnel reports and realtime reports. Write tools (annotations, custom dimensions, key events) only exist with `--allow-write` and the edit scope. Don't switch them on.

**Setup:**
```
gcloud auth application-default login --scopes https://www.googleapis.com/auth/analytics.readonly,https://www.googleapis.com/auth/cloud-platform --client-id-file=YOUR_CLIENT_JSON_FILE
```
```
claude mcp add analytics-mcp --scope user -e GOOGLE_APPLICATION_CREDENTIALS=PATH_TO_CREDENTIALS_JSON -e GOOGLE_CLOUD_PROJECT=YOUR_PROJECT_ID -- pipx run analytics-mcp
```

Both Google servers can share one credentials file if you sign in once with all three scopes.

**Risks:** read-only scope; low. Reports can include revenue and, on some properties, user-level data; keep it out of anything that leaves the team.

## Search Console MCP

There's no official Google server. The Search Console API itself is free. The suggested community server is [AminForou/mcp-gsc](https://github.com/AminForou/mcp-gsc) (MIT, runs locally). Read its code before installing, as with any community server.

**Needs:** [uv](https://docs.astral.sh/uv/), the Search Console API enabled, and an OAuth "Desktop app" client.

**What it can do:** search analytics by query, page, country and device, period comparisons, URL inspection, indexing issues, sitemaps. Write tools (submit or delete sitemaps, add or delete sites) are off unless `GSC_ALLOW_WRITE` or `GSC_ALLOW_DESTRUCTIVE` is set. Leave both unset.

**Setup:**
```
claude mcp add gsc --scope user -e GSC_OAUTH_CLIENT_SECRETS_FILE=PATH_TO_CLIENT_SECRETS_JSON -- uvx mcp-search-console
```
The first run opens a browser to sign in.

**Risks:** read-only by default. Its optional SSE mode has no authentication; don't use it. The author sells a hosted version; the local one is enough.

## Exa

AI web search ([exa.ai](https://exa.ai), [MCP docs](https://exa.ai/docs/reference/exa-mcp)). Good for reading competitors' pages, pricing, reviews and news.

**Cost:** search and page fetching work with no account at a free rate limit. A free account adds $10 of credit a month with no card. Search is $4–7 per 1,000 requests after that, so the free credit covers normal use.

**Setup:**
```
claude mcp add --transport http exa https://mcp.exa.ai/mcp
```

**Risks:** read-only. Queries go to Exa, so don't put client names in searches if the client is confidential; search for the competitor instead.

## FFmpeg

Already installed on this machine (9.0.2). Elsewhere: `winget install Gyan.FFmpeg` or `brew install ffmpeg`. Free and open source.

The Gyan full build includes the `whisper` filter for transcribing captions locally; it needs a free [whisper.cpp model file](https://github.com/ggml-org/whisper.cpp) (download `ggml-base.en.bin` once).

**Risks:** works on local files only. Always write to new files and keep the originals.

## HyperFrames

HeyGen's open-source HTML-to-video framework ([heygen-com/hyperframes](https://github.com/heygen-com/hyperframes), Apache-2.0). Renders locally with Node 22+ and FFmpeg; no HeyGen account needed to render.

**Setup:**
```
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
```

**Risks:** local only. HeyGen also has a separate hosted connector that edits and shares videos in a HeyGen account; it isn't needed here.

## Already connected

- **Meta Ads:** reads and **writes**. It can create and change campaigns, ad sets, ads, audiences and budgets. The skills only read and draft; any change needs a yes in the chat. Its `ads_library_search` tool reads the public Ad Library.
- **Windsor.ai:** one query across Google Ads, Meta, LinkedIn, GA4 and others. The free plan limits data sources and refreshes; check what the team's plan covers.
- **Specwell:** format specs and campaign plans for the team's clients. It writes plans inside Specwell, not to the ad platforms.
- **SearchTheTrend, Canva, Adobe, Google Drive, Gmail:** see the quick view. Gmail can send email; the skills only draft.
- **Marketing plugin connectors** (Ahrefs, Similarweb, Supermetrics, HubSpot, Klaviyo, Amplitude, Canva): sign in with `/mcp` in Claude Code first. They're optional.
