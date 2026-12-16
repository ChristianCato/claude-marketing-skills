---
name: mkt-start
description: Start here for agency PPC, SEO and client work. Checks which connectors and exports are available, works out which job is being asked for (account audit, search terms, pacing, keywords, SEO quick wins, competitors, ad creative or a client report), runs the right mkt- skills in order and hands off to ppc- and marketing: skills where they cover it. Use at the start of any marketing task, when unsure which skill fits, for the Monday or Friday routine in the playbook, or when the user types /mkt-start.
---

# Start here

The front door to the marketing skills. It works out what the job is, checks what Claude can actually reach, and runs the skills in the right order. Nothing here costs money: every connector it relies on is free, and the paid ones from the marketing plugin are only used if the team already has an account.

## 1. Work out the job

Match the request to a row. If two fit, run them in the order shown.

| The ask sounds like | Run |
| --- | --- |
| "Audit this account", "why is CPA up", "what should we change in Google Ads / Meta" | [`mkt-account-audit`](../mkt-account-audit/SKILL.md), then [`mkt-search-terms`](../mkt-search-terms/SKILL.md) |
| "Find negatives", "where's the wasted spend", "what are people actually searching" | [`mkt-search-terms`](../mkt-search-terms/SKILL.md) |
| "Are we on budget", "will we underspend this month" | [`mkt-pacing`](../mkt-pacing/SKILL.md) |
| "Build a keyword list", "new campaign for X", "what do people search for" | [`mkt-keywords`](../mkt-keywords/SKILL.md) |
| "Quick SEO wins", "why did organic drop", "should we bid on terms we rank for" | [`mkt-seo-wins`](../mkt-seo-wins/SKILL.md) |
| "What are competitors running", "who else is bidding on this" | [`mkt-competitors`](../mkt-competitors/SKILL.md) |
| "Resize this video for Meta", "cut a 15-second version", "add captions" | [`mkt-ad-creative`](../mkt-ad-creative/SKILL.md) |
| "Client report", "monthly update", "what happened this week" | [`mkt-client-report`](../mkt-client-report/SKILL.md) |
| The landing page, apply flow, tracking or anything after the click on a recruitment campaign | `ppc-review` and the other `ppc-` skills, if installed |
| A campaign plan from a brief | `marketing:campaign-plan`, then Specwell `build_plan` to set it up |
| A technical SEO audit of a site | `marketing:seo-audit` |
| A written competitor brief | `marketing:competitive-brief`, fed by `mkt-competitors` |

## 2. Check what Claude can reach

Before running anything, find out which sources are live. Try a cheap read on each one the job needs (list accounts, list properties). Don't guess from the tool list: a connector can be listed and still need signing in.

| Source | Used for | If it isn't there |
| --- | --- | --- |
| Google Ads MCP | Account audit, search terms, pacing, keyword performance | Ask for a CSV export from the Google Ads UI (each skill says which report) |
| Meta Ads connector | Meta audit, pacing, the Meta Ad Library | Ads Manager export, or the Ad Library website |
| Windsor.ai | Cross-channel numbers for reports and pacing | Platform exports |
| Google Analytics MCP | Sessions, key events and revenue by channel | GA4 Explore export |
| Search Console MCP | SEO quick wins, paid and organic overlap | Search Console › Performance › Export |
| Exa | Competitor and market research on the open web | Normal web search |
| Specwell | Ad formats and limits, writing ads into a plan | The platform's own spec pages |
| FFmpeg | Ad creative | Install it: `winget install Gyan.FFmpeg` (Windows) or `brew install ffmpeg` |
| Ahrefs, Similarweb, Supermetrics, HubSpot, Klaviyo | Extra data where the team has an account | Skip; nothing depends on them |

[CONNECTORS.md](../../CONNECTORS.md) has setup steps and what each one can change.

Say in one line what's live and what's missing before starting, so the person knows what the answer rests on.

## 3. Ground rules for every mkt- skill

- **Read first, change second.** Draft every change (negatives, budgets, bids, ad copy) as a list. Only apply it through a connector when the person says so in the chat, for that change.
- **Never pause, launch or change budgets on a client account** without an explicit yes. Spend is the client's money.
- **Money in the account's currency**, with the date range on every number.
- **Say what the numbers rest on**: which account, which dates, which connector or export. If a source was missing, say which checks were skipped.
- **No client names or personal data in anything that leaves the team** unless the person asks.
- **Never paste passwords or API keys into the chat.** Connectors sign in through the browser or a local credentials file.

## 4. Hand-off

End with: what was done, what's drafted and waiting for a yes, and which skill to run next. For the weekly rhythm, see [PLAYBOOK.md](../../PLAYBOOK.md).
