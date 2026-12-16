---
name: mkt-keywords
description: Build or extend a keyword list for paid search and SEO using free sources: Google Ads Keyword Planner, the account's own search terms, Search Console queries and Google Trends, plus Ahrefs if the team has it. Groups keywords by intent into ad groups or page topics, picks match types, adds starter negatives, estimates volume and cost honestly, and hands the result to Specwell or a campaign build. Use for a new campaign or client, a new product or location, a content plan, or when asked what people search for.
---

# Keywords

Good keyword research starts from what's already proven: the client's own converting search terms and the queries their site already ranks for. Planner volumes come second, and they're rounded estimates, so treat them as a ranking, not a forecast.

## How to use this skill

**What you need first:** the product, service or role, the locations served, and the landing pages available. Then whichever of these exist:
- The account's search terms report (see [`mkt-search-terms`](../mkt-search-terms/SKILL.md)): free, and the best source there is.
- Search Console queries for the site (Search Console MCP, or Performance › Queries › Export).
- Keyword Planner ideas and volumes. Free with any Google Ads account: Tools › Keyword Planner › Discover new keywords, then download. Accounts with little spend see volume ranges, not numbers; say so.
- Google Trends for seasonality and comparing terms (trends.google.com, free).
- Ahrefs Keywords Explorer, if the team's account is connected. Optional.

Nothing here needs a paid tool.

---

## 1. Gather seeds

- Start with how customers describe the thing, not the client's internal name. For recruitment that's "HGV driver jobs", not "Logistics Operative II" (see `ppc-job-ads`).
- Pull seeds from: converting search terms, Search Console queries with impressions, competitor ad copy (`mkt-competitors`), the client's sales or recruiter team, and "People also ask" on a real search.
- For each seed, get Planner ideas and keep the ones a buyer would type.

## 2. Group by intent

| Intent | Examples | Paid search | SEO |
| --- | --- | --- | --- |
| Ready to act | "book boiler service leeds", "apply hgv driver job" | Core ad groups, exact and phrase | Service or job pages |
| Comparing | "best crm for recruiters", "x vs y" | Separate ad groups, watch CPA | Comparison pages, guides |
| Learning | "how to become an hgv driver" | Usually exclude, or cheap remarketing lists | Articles |
| Wrong fit | "free", "salary", "course", "diy" | Negatives | Ignore |

- One ad group (or one page) per tight theme: every keyword in it should be happy with the same ad and landing page.
- Location: if the service is local, use location targeting rather than putting every town in the keyword, unless "near me" or "in <town>" searches convert differently.

## 3. Match types and negatives

- **Exact** for proven terms and anything expensive. **Phrase** for themes with useful variants. **Broad** only on campaigns with smart bidding and enough conversions to steer it, and only with a solid negative list.
- Starter negatives for every new campaign: the "wrong fit" row above, other locations, and competitors (unless bidding on them is a decision someone made).
- Check the new keywords against existing campaigns so two campaigns don't compete for the same search.

## 4. Estimate honestly

- Planner's top-of-page bid range is a rough guide to CPC; the real CPC depends on Quality Score and competition.
- Rough monthly clicks = volume × the share of searches you expect to win × expected CTR. Give a range and say it's an estimate.
- Trends: flag seasonal terms and when they peak, so budget can follow.

## 5. Hand off

- For a campaign build, write the list in Specwell's keyword format (one per line, `[exact]`, `"phrase"`, plain for broad) and add it with `add_ad_group`, or give a CSV for Google Ads Editor.
- For SEO, give one row per page topic: main keyword, close variants, intent, and the URL it belongs to (existing or new).

---

## Output format

```
## Keywords: Boiler servicing, Leeds and Bradford (Planner, 12 months to Nov 2026)

Sources: search terms (90 days), Search Console, Keyword Planner (ranges), Trends.
Seasonality: searches peak Sept to Nov at about 1.8× the summer low.

### Ad group: Boiler service
| Keyword | Match | Avg monthly searches | Top-of-page bid | Source |
| --- | --- | --- | --- | --- |
| boiler service leeds | exact | 500–5K | £2.10–£6.80 | search terms (11 conv.) |
| "boiler service near me" | phrase | 5K–50K | £1.90–£5.40 | Planner |

### Negatives (campaign)
free, course, jobs, diy, manual, parts

### Estimate
Roughly 900–1,600 clicks a month at £2.50–£4.00 if impression share is 40–60%. Planner shows ranges on this account, so treat this as a range, not a forecast.
```
