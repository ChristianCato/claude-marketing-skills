---
name: mkt-account-audit
description: Audit a Google Ads or Meta Ads account inside the platform and score it out of 100. Covers conversion goals, campaign structure, bid strategy against conversion volume, budgets limiting good campaigns, match types, Quality Score and its three parts, ad strength and assets, Performance Max and Advantage+ setup, audiences, locations and schedules, and change history. Lists each deduction with its points and drafts the fixes for approval. Use when taking on a new client, when CPA or ROAS moves, before a quarterly review, or when asked what to change in an ad account.
---

# Account audit

Everything inside the ad platform. What happens after the click (landing page, apply flow, tracking on the site) belongs to `ppc-review` and the `ppc-` skills; run those too if the account sends traffic to pages the agency can change.

## How to use this skill

**What you need first:** read access to the account. With the Google Ads MCP or the Meta Ads connector, query it directly. Without them, ask for: the campaigns, ad groups and keywords reports (last 90 days, with conversions and value), the conversion actions list (Goals › Summary), and screenshots of each campaign's settings. Also ask what the client counts as success: leads, sales, applications, and the target CPA or ROAS.

1. Confirm the goal and target, and note the date range.
2. Score each area in section 1 before changing anything.
3. Draft fixes. Apply nothing to a client account without a yes in the chat.
4. Run [`mkt-search-terms`](../mkt-search-terms/SKILL.md) for search accounts; it's the most common source of waste.

---

## 1. What to check and what it costs

Start at 100. Each finding has a severity: a blocker costs 15, a major 8, a minor 3. Name the campaign and the number behind every deduction.

**Conversions (check first: everything else depends on them)**
- Primary conversions are the things the client pays for. Page views, scrolls or "apply button clicks" as primary goals are a blocker.
- No duplicate counting: two tags for the same form, or GA4 imports alongside the Google Ads tag for the same action (major).
- Values set where the business has them, so value-based bidding is possible (minor).
- A conversion recorded in the last 7 days on every active primary action (blocker if not).

**Bidding against volume**
- Automated bidding needs data. Google's guidance for target CPA and target ROAS is enough conversions in the last 30 days for the campaign to learn; low-volume campaigns on tCPA swing wildly. Flag campaigns with fewer than about 15 conversions a month on a target (major) and suggest maximise conversions or pooling via a portfolio strategy.
- Target set far below the actual CPA throttles spend. Compare target to the last 30 days' actual (major if more than 30% apart).
- Recent bid strategy changes: count the learning periods in change history before judging results.

**Budgets**
- Campaigns "limited by budget" with a CPA at or under target are losing cheap conversions (major). Campaigns with spare budget and a CPA well over target are wasting it.
- Search lost impression share (budget) vs (rank): budget means money, rank means ads, Quality Score or bids.

**Structure and match types**
- Each ad group has one theme, and its ads and landing page match it.
- Brand and generic in separate campaigns, so brand doesn't flatter generic numbers (major).
- Broad match only with smart bidding and enough conversions; broad on manual CPC is a major.
- The same keyword in several ad groups competing with itself (minor).

**Quality Score (search)**
- Read the three parts, not the number: expected CTR, ad relevance, landing page experience. Below average on landing page experience points to `ppc-speed` and `ppc-message-match` or `marketing:seo-audit`; on ad relevance, to the ad copy.
- Weight it by spend: a QS of 3 on a keyword spending £5 doesn't matter.

**Ads and assets**
- At least one responsive search ad per ad group with distinct headlines; pinned headlines kept to a minimum (pinning cuts the combinations).
- Sitelinks, callouts and structured snippets at account or campaign level (minor each if missing).
- Performance Max: asset groups split by theme or product, all asset types filled, audience signals set, brand exclusions where brand is covered elsewhere, and the final URL expansion setting chosen on purpose.

**Meta**
- Advantage+ campaigns: enough conversion events per ad set per week for the optimisation event chosen (Meta's guidance is roughly 50 a week to leave learning); otherwise optimise for an event higher up the funnel.
- Creative fatigue: frequency rising with CTR falling over two weeks.
- Special Ad Category set for employment, housing, credit and social issues (blocker if missing; ads get rejected or break the rules).
- Placements and audience overlap between ad sets.

**Housekeeping**
- Locations: "presence" not "presence or interest" unless the client wants people searching about the area (major for local businesses).
- Ad schedule matches when the client can answer the phone, if calls matter.
- Auto-applied recommendations: list which are switched on. Nobody should be surprised by changes Google made.

## 2. Verdict

| Score | Verdict |
| --- | --- |
| 90–100 | In good shape |
| 75–89 | Worth a tidy-up |
| 60–74 | Needs work |
| Below 60 | Fix before adding budget |

An open blocker means "Fix before adding budget", whatever the number.

---

## Review output format

```
## Account audit: <client>, Google Ads (<date range>)

Score: 64/100, Needs work. Goal: leads at £45 CPA (actual £61).
- −15 "Contact page view" is a primary conversion (inflates conversions 3×)
- −8  Brand and generic in one campaign ("Search – All")
- −8  "Generic – Broad" on tCPA £30 with 6 conversions in 30 days
- −3  No sitelinks on 4 of 6 campaigns
- −2  ...

### Drafted, waiting for a yes
- Set "Contact page view" to secondary
- Split brand into its own campaign (keywords listed below)
- Switch "Generic – Broad" to maximise conversions until it reaches 15+ a month

### Needs the client
- Confirm which form submissions are real leads (two forms fire the same tag)
```
