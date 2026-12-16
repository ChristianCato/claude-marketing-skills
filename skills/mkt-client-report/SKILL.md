---
name: mkt-client-report
description: Write a weekly or monthly client report for paid media and SEO: pulls the numbers from Windsor.ai, the Google Ads MCP, the Meta Ads connector, Google Analytics and Search Console, compares against the previous period, target and last year, explains what changed and why in plain English, lists what the agency did and what's next, and flags anything the client needs to decide. Use for weekly updates, monthly or quarterly reviews, before a client call, or when asked what happened on an account.
---

# Client report

A client report answers four questions in this order: are we on target, what changed, why, and what are we doing about it. The numbers back the story; they aren't the story. A client should be able to read the first five lines and know whether to worry.

## How to use this skill

**What you need first:** the client's goal and targets (CPA, ROAS, leads, applications, budget), the period, and who reads it (a marketing manager wants detail, a director wants the top five lines). Numbers come from:
- **Windsor.ai:** one query across Google Ads, Meta, LinkedIn, GA4 and more. The quickest route for cross-channel totals.
- **Google Ads MCP** and the **Meta Ads connector:** for campaign-level detail and the reasons behind a change.
- **Google Analytics MCP:** sessions, key events and revenue by channel.
- **Search Console MCP:** organic clicks and positions, if SEO is in scope.
- The team's notes on what changed this period (budget moves, new ads, tests). Ask if there are none: "what we did" can't be invented.

`marketing:performance-report` covers general marketing reporting; this skill is for agency paid media and SEO. Recruitment campaigns can add the stages after the click from `ppc-candidate-journey`.

---

## 1. Pull the numbers

- The same date range on every source, and say which. Platforms report conversions by click date and GA4 by session date, so totals won't match exactly. Say which source is the headline number and stick to it every month.
- Compare against: the previous period, the target, and the same period last year if there is one (to separate seasonality from performance).
- Check before writing: spend matches the pacing sheet, conversions aren't doubled (see `mkt-account-audit`), and nothing is in the incomplete current day.

## 2. Find what changed and why

For each big movement (more than 15% or more than the target gap):
- Split by platform, then campaign, then device or audience, until one place explains most of it.
- Look for the cause in: change history, budget changes, new or paused ads, disapprovals, auction insights (a new competitor), seasonality (Trends, last year), tracking changes, site changes.
- If the cause isn't clear, say so and say what's being checked. Don't guess with confidence.

## 3. Write it

- **Top five lines:** spend against budget, the main result against target, the one thing that changed most, the main action, any decision needed. A client who reads nothing else should still know where things stand.
- Plain English. "Cost per lead rose from £41 to £52 because two of the cheapest keywords lost rank to a new competitor", not "CPL increased 26.8% due to auction dynamics".
- Every number with its comparison. "212 leads" means nothing; "212 leads, up from 180, target 200" does.
- One table for the headline numbers, one per platform at most. Charts only where a trend matters (see the `dataviz` skill or `ui-dashboards` if building one).
- "What we did" lists real actions with dates. "What's next" has owners and dates.
- Keep internal notes (margins, team issues, the other clients) out.

## 4. Before it goes

- Re-check every number against the source once.
- Read it as the client: is there anything that sounds defensive, vague or like jargon?
- It's drafted for a person to send. Don't email it to the client from a connector unless asked in the chat.

---

## Output format

```
# Northline: November 2026 paid media report

**On target.** £15,840 spent of £16,000. 412 applications at £38.45 each (target £42, October £44.10).
The biggest change: Meta cost per application fell 22% after the new "home every night" videos went live on 6 Nov.
Next: move £1,500 from Google generic to Meta for December, which needs your approval by 1 Dec.

| | Nov | Oct | Target | Nov 2025 |
| --- | --- | --- | --- | --- |
| Spend | £15,840 | £15,920 | £16,000 | £12,300 |
| Applications | 412 | 361 | 381 | 288 |
| Cost per application | £38.45 | £44.10 | £42.00 | £42.71 |

## What changed
...
## What we did
- 6 Nov: launched three 9:16 videos on Meta
- 12 Nov: added 41 negative keywords (£620 a month of "HGV training course" searches)
## What's next
- Move £1,500 to Meta (needs your yes) · Christian · 1 Dec
```
