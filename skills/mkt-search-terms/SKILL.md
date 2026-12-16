---
name: mkt-search-terms
description: Mine a Google Ads or Microsoft Ads search terms report for wasted spend, negative keywords and new keywords worth adding. Groups irrelevant terms into themes, costs each theme in money, drafts negatives at the right level and match type without blocking converting traffic, and lists converting terms to add as exact or phrase keywords. Covers Search, Shopping and Performance Max search term insights. Use weekly on any search account, when CPA rises, after broadening match types, or when asked for negatives or wasted spend.
---

# Search terms

The search terms report is where broad match and Performance Max show what they actually bought. Read it every week. The waste is rarely one silly query; it's a theme ("free", "jobs", a competitor's brand, the wrong location) spread across hundreds of rows.

## How to use this skill

**What you need first:** the search terms report for the last 30 days (90 for small accounts), with campaign, ad group, match type, the keyword that triggered it, clicks, cost, conversions and conversion value. With the Google Ads MCP, query `search_term_view`. Without it: Google Ads › Insights and reports › Search terms › Download (CSV). Also the current negative keyword lists, so you don't suggest what's already there.

1. Pull the report and the existing negatives.
2. Work through sections 1 to 4.
3. Write the report (format at the end). Draft every negative; apply nothing until the person says yes.

---

## 1. Read it the right way

- **Sort by cost, not clicks.** The expensive irrelevant terms matter; a hundred one-click oddities rarely do.
- **Judge by theme, not row.** Group terms by the word or idea that makes them wrong: `free`, `jobs`/`careers` on a product account, `course`, `salary`, a place you don't serve, a competitor, DIY intent. Cost the theme.
- **Separate "wrong" from "not converting yet".** A relevant term with 8 clicks and no conversion isn't a negative. Wait for enough clicks to judge: roughly the clicks it normally takes the account to get one conversion, times two.
- **Expect hidden rows.** Google only shows terms searched by enough people, so part of the spend sits in terms you can't see. Say what share of cost the visible terms cover.

## 2. Draft negatives at the right level

| Level | Use for |
| --- | --- |
| Account-level negatives | Terms wrong for the whole business ("free", "jobs" on a non-recruitment client, adult terms). Applies to Search, Shopping and Performance Max |
| Shared negative list | Themes shared by several campaigns (competitors, other locations) |
| Campaign | Wrong for this campaign but right for another (stop the generic campaign taking brand searches) |
| Ad group | Steering traffic between ad groups in one campaign |

- **Match type for negatives:** negative broad blocks searches containing all the words in any order; negative phrase blocks the words in that order; negative exact blocks only that search. Negatives don't match close variants or misspellings, so add the plural and common misspellings yourself.
- **Single words are dangerous.** Before adding a one-word negative, search the last 90 days of terms for every converting query containing it. "Cheap" might be waste on a premium brand and the best converter on another.
- **Performance Max:** use account-level negatives and, where it's available on the account, campaign-level negatives. Check the search term insights report (Insights › Search terms) for PMax, which groups terms into categories.

## 3. Find keywords to add

- **Converting terms not yet keywords:** add as exact (and phrase if the theme has variants) in the right ad group. If the ad group's ad doesn't mention the term, flag the ad for a rewrite.
- **Terms leaking between ad groups:** a term belongs where its ad and landing page match best. Add it there and negative it elsewhere.
- **Brand terms in generic campaigns:** move them to a brand campaign so generic performance isn't flattered.

## 4. Cost it

For each theme: clicks, cost and conversions in the period, and the monthly cost if nothing changes. Total the waste and give it as a share of spend. That number is what goes in the client report.

---

## Review output format

```
## Search terms: <account> (<date range>)

Visible terms cover 78% of search cost (£14,200 of £18,150).
Waste found: £1,940 (11% of spend), 9 themes.

| Theme | Example terms | Clicks | Cost | Conv. | Negative (level, match) |
| --- | --- | --- | --- | --- | --- |
| jobs/careers | "acme jobs", "warehouse careers acme" | 412 | £620 | 0 | jobs, careers (account, broad) |
| free | "free crm trial no card" | 96 | £310 | 0 | free (account, broad) |

### Keywords to add
- [crm for recruiters] exact, ad group "Recruitment CRM" (14 conv., £38 CPA, not a keyword)

### Checked and kept
- "cheap" appears in 3 converting terms; not negated.

### Waiting for a yes
- Add the 9 negative themes above (22 negatives)
- Add 6 new exact keywords
```
