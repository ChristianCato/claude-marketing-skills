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

## Google setup, once for all three

The Google Ads, Google Analytics and Search Console servers share one Google Cloud project and one sign-in. It takes about 15 minutes and costs nothing.

**Why it's free:** the Google Ads API, the Analytics APIs and the Search Console API have no charge, only daily limits that normal use never reaches. Don't link a billing account to the project. A project with no billing account can't be charged for anything; if a Google screen asks for billing, stop.

**Needs:** Python 3.11+, [pipx](https://pipx.pypa.io) and [uv](https://docs.astral.sh/uv/) (`python -m pip install --user pipx uv`), and the [gcloud CLI](https://cloud.google.com/sdk/docs/install) (`winget install Google.CloudSDK` on Windows).

1. **Sign gcloud in** with the work Google account that has access to the ad accounts: `gcloud auth login`. The first time, accept the Google Cloud terms in the [console](https://console.cloud.google.com).
2. **Create the project and switch the APIs on:**
   ```
   gcloud projects create PROJECT_ID --name="Claude marketing skills"
   gcloud services enable googleads.googleapis.com analyticsadmin.googleapis.com analyticsdata.googleapis.com searchconsole.googleapis.com cloudresourcemanager.googleapis.com --project PROJECT_ID
   ```
3. **Create the OAuth client** in the console, under [Google Auth Platform](https://console.cloud.google.com/auth/overview):
   - **Get started:** an app name, your email, audience **Internal** if the account is on Google Workspace, otherwise **External**.
   - **Audience:** with External, add yourself under **Test users**.
   - **Clients › Create client:** type **Desktop app**, then **Download JSON**. Keep the file out of every repo; `~/.claude/mcp/` is a good home.
4. **Sign in once with all the read scopes:**
   ```
   gcloud auth application-default login --scopes=https://www.googleapis.com/auth/adwords,https://www.googleapis.com/auth/analytics.readonly,https://www.googleapis.com/auth/webmasters.readonly,https://www.googleapis.com/auth/cloud-platform --client-id-file=PATH_TO_CLIENT_JSON
   gcloud auth application-default set-quota-project PROJECT_ID
   ```
   Google says it hasn't verified the app; that's expected for your own app. The credentials are saved to `application_default_credentials.json` in the gcloud config folder (`%APPDATA%\gcloud` on Windows, `~/.config/gcloud` elsewhere).
5. **Add the three servers** (sections below), then restart Claude Code.

**Signing in again:** an External app left in "Testing" loses its sign-in after 7 days. When the servers start failing with an auth error, run the command in step 4 again. An Internal app, or a published one, doesn't expire.

**Wrong browser profile?** gcloud opens the default browser. To use another Chrome profile, copy the link it prints into that profile.

## Google Ads MCP

Google's own server ([googleads/google-ads-mcp](https://github.com/googleads/google-ads-mcp), Apache-2.0; [setup guide](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server)). Runs on your machine and queries the Google Ads API with GAQL.

**What it can do:**
- Read: `customers_list_accessible_customers`, `search_search` (any report: campaigns, search terms, auction insights, change history), `metadata_get_resource_metadata`.
- Change: negative keywords and shared negative lists, labels, and assets (create, upload video). Each change is validated first and needs a second confirming call. It can't create or pause campaigns, or change budgets or bids.

**Make it read-only.** Save this as `~/.claude/mcp/google-ads-tools.yaml`; with it, only the three read tools load:
```yaml
namespaces:
  customers: true
  search: true
  metadata: true
  labels: false
  assets: false
  criteria: false
```

**Add it:**
```
claude mcp add google-ads --scope user -e GOOGLE_CLOUD_PROJECT=PROJECT_ID -e GOOGLE_APPLICATION_CREDENTIALS=PATH_TO_application_default_credentials.json -e GOOGLE_ADS_MCP_TOOLS_CONFIG=PATH_TO/google-ads-tools.yaml -- pipx run --spec google-ads-mcp==0.0.6 google-ads-mcp
```
Add `-e GOOGLE_ADS_LOGIN_CUSTOMER_ID=MANAGER_ID` (10 digits, no dashes) to query client accounts through a manager account.

**Access level:** Google retired developer tokens on 9 September 2026; access now belongs to the Cloud project. A new project can list the accounts you can reach but only report on test accounts, with the error "only approved for use with test accounts". Apply for Explorer or Basic access for the project ([access levels](https://developers.google.com/google-ads/api/docs/api-policy/access-levels)). Applying is free.

**Risks:** Google has no read-only Ads scope, so the credentials file could change an account if other software used it. Keep it private. With the tools file above, Claude can only read.

## Google Analytics MCP

Google's own server ([googleanalytics/google-analytics-mcp](https://github.com/googleanalytics/google-analytics-mcp), Apache-2.0, marked experimental).

**What it can do:** read account summaries, property details, key events, custom dimensions, and run reports, funnel reports and realtime reports. Write tools (annotations, custom dimensions, key events) only exist with `--allow-write` and the edit scope. Don't switch them on.

**Add it:**
```
claude mcp add google-analytics --scope user -e GOOGLE_CLOUD_PROJECT=PROJECT_ID -e GOOGLE_APPLICATION_CREDENTIALS=PATH_TO_application_default_credentials.json -- pipx run analytics-mcp
```

It only sees properties the signed-in Google account has been given access to in GA4. An empty account list means that login has no GA4 access yet; ask the property admin to add it as a Viewer.

**Risks:** read-only scope; low. Reports can include revenue and, on some properties, user-level data; keep it out of anything that leaves the team.

## Search Console MCP

There's no official Google server. The Search Console API itself is free. The suggested community server is [AminForou/mcp-gsc](https://github.com/AminForou/mcp-gsc) (MIT, runs locally). Version 0.6.0 was read before recommending it; read the code again before upgrading, as with any community server.

**What it can do:** search analytics by query, page, country and device, period comparisons, URL inspection, indexing issues, sitemaps. Its write tools (submit or delete sitemaps, add or delete sites) are listed but refuse to run unless `GSC_ALLOW_WRITE` or `GSC_ALLOW_DESTRUCTIVE` is set. Leave both unset.

**Add it,** reusing the Google sign-in from above instead of its own browser login:
```
claude mcp add search-console --scope user -e GSC_SKIP_OAUTH=true -e GSC_CREDENTIALS_PATH=PATH_TO_application_default_credentials.json -- uvx mcp-search-console
```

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

Install with `winget install Gyan.FFmpeg` (Windows) or `brew install ffmpeg` (Mac). Free and open source.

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
