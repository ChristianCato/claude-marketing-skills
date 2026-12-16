# The playbook

How the connectors and skills fit into a normal agency week. Every step reads data and drafts changes; a person approves anything that touches a live account or goes to a client.

```
 Monday            Tuesday–Thursday            Friday             Monthly
 ──────            ────────────────            ──────             ───────
 mkt-pacing   ──►  mkt-account-audit      ──►  mkt-client-report  mkt-competitors
 mkt-search-terms  mkt-keywords                (weekly update)    mkt-seo-wins
                   mkt-ad-creative                                mkt-client-report
                   ppc- skills (after the click)                  (monthly review)
```

## Monday: money first (30 minutes)

| Step | Ask Claude | Skill | Sources |
| --- | --- | --- | --- |
| 1 | "/mkt-pacing for all clients, data to yesterday" | `mkt-pacing` | Google Ads MCP, Meta Ads, Windsor.ai, budget sheet on Drive |
| 2 | "Search terms for the last 7 days on Northline and Brightcare. Find the waste." | `mkt-search-terms` | Google Ads MCP |
| 3 | Approve or reject the drafted budget changes and negatives | | |

Pacing can run by itself: set a scheduled task to run `mkt-pacing` every Monday at 8am and post the table to the team. Keep it read-only.

## Tuesday to Thursday: improve

Pick by what Monday turned up.

| Situation | Ask Claude | Skills |
| --- | --- | --- |
| CPA up, or an account nobody's looked at for a while | "Audit the Brightcare Google Ads account against a £45 CPA target." | `mkt-account-audit` |
| New campaign, product, location or role | "Build keywords for boiler servicing in Leeds and Bradford." Then "Put them into a Specwell plan." | `mkt-keywords`, then `marketing:campaign-plan` and Specwell |
| Client sent new video or images | "Make 9:16, 4:5 and 1:1 versions of this, 15 seconds, with captions." | `mkt-ad-creative` |
| Clicks but few conversions on a recruitment campaign | "/ppc-review for Northline drivers." | `ppc-review` and the `ppc-` skills |
| Landing page experience below average | "Why is landing page experience below average on these keywords?" | `mkt-account-audit`, then `ppc-speed`, `ppc-message-match` |

## Friday: tell the client (20 minutes a client)

| Step | Ask Claude | Skill |
| --- | --- | --- |
| 1 | "Weekly update for Northline: spend, applications against target, what changed, what we did." | `mkt-client-report` |
| 2 | Read it, fix anything that's wrong, send it yourself | |

## Monthly

| When | Ask Claude | Skills |
| --- | --- | --- |
| First week | "Monthly report for Northline, November, against target and last year." | `mkt-client-report` |
| First week | "What are Northline's competitors running on Meta and Google this month?" | `mkt-competitors` |
| Mid-month | "SEO quick wins for example.co.uk, and which paid terms we already rank for." | `mkt-seo-wins` |
| Day 20 onwards | "/mkt-pacing: what's realistic to land each client on budget?" | `mkt-pacing` |

## New client

1. `mkt-start` to check which accounts Claude can reach and what's missing.
2. `mkt-account-audit` on every ad account.
3. `mkt-search-terms` on the last 90 days.
4. `mkt-competitors` for the pitch or kick-off.
5. `mkt-seo-wins` if SEO is in scope.
6. Agree targets and the report format, then the weekly rhythm above takes over.

## How the data flows

| Question | First choice | Fallback |
| --- | --- | --- |
| What did we spend and get? | Windsor.ai (all platforms) | Google Ads MCP, Meta Ads, exports |
| What did people search? | Google Ads MCP (`search_term_view`) | Search terms CSV |
| What happened on the site? | Google Analytics MCP | GA4 export |
| What do we rank for? | Search Console MCP | Search Console export |
| What are competitors doing? | Meta Ad Library, Transparency Center, SearchTheTrend, Exa | The websites directly |
| What size and length can this ad be? | Specwell `get_format_spec` | Platform spec pages |

Setup for each source is in [CONNECTORS.md](CONNECTORS.md).
