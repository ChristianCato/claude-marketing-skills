---
name: mkt-seo-wins
description: Find SEO quick wins and the overlap between paid and organic search from Google Search Console data. Covers queries ranking on page two, pages with a low click-through rate for their position, two pages competing for the same query, traffic drops and their cause, and which search terms are worth bidding on (or not) given organic rankings. Uses the Search Console MCP or an export, plus the Google Ads search terms. Use monthly, after a traffic drop, when planning content, or when asked whether to bid on terms the site already ranks for.
---

# SEO quick wins

Search Console is free and shows what Google actually showed and what people clicked. Most quick wins are already in it: pages that nearly rank, titles nobody clicks, and two pages fighting each other. This skill finds them and prices them in clicks. Technical audits (crawl, speed, schema, indexing at scale) belong to `marketing:seo-audit`.

## How to use this skill

**What you need first:** Search Console access for the site, through the Search Console MCP or an export (Performance › Search results, last 3 months, with Queries and Pages tabs; export to Sheets or CSV). For the paid overlap, the Google Ads search terms report for the same dates. Search Console data runs about two days behind and keeps 16 months.

1. Pull queries and pages for the last 3 months, and the same period a year ago if a drop is the question.
2. Run sections 1 to 5.
3. Write the report. Draft title and content changes; don't edit a live site unless the person owns the code and asks.

---

## 1. Page-two queries

- Queries with an average position of 8 to 20 and real impressions. Moving from position 11 to 5 changes clicks far more than moving from 30 to 20.
- For each, find the ranking page and check: is the query in the title and main heading, is there a section that answers it, and does the page link to it from somewhere relevant?
- Rank by impressions × the click rate the page would get at a top-five position. Say it's an estimate.

## 2. Low click rate for the position

- Compare each page's CTR against the site's own CTR for the same position band (use the site's numbers, not industry tables).
- Low CTR at a good position usually means the title or description doesn't match what the searcher wanted, or a rich result or AI overview is taking the click.
- Draft a new title and meta description for the worst five, written for the query that brings the most impressions.

## 3. Pages competing for the same query

- A query where two or more URLs swap in and out over the period. Google can't decide, so neither ranks well.
- Fix by choosing one page: merge the content, redirect the weaker one or make the pages clearly different, and point internal links at the chosen page.

## 4. Drops

- Compare the same weeks year on year to separate seasonality from a real drop.
- Split by page, query, country and device to find where it fell. One page or one query is a fix; everything at once points to a Google update, a site change (migration, robots, noindex, redirects) or tracking.
- Check the dates against Google's Search Status Dashboard for confirmed updates.

## 5. Paid and organic overlap

Match the Google Ads search terms against the Search Console queries:

| Organic position | Paid search | Suggestion |
| --- | --- | --- |
| 1–3, no competitors bidding | Spending on the term | Test pausing it in one region or for two weeks; check total clicks, not just paid |
| 1–3, competitors bidding | Spending | Usually keep: competitors take the top of the page otherwise |
| Not ranking (beyond 20) | Converting well | A content gap: brief a page for it |
| 4–20 | Spending | Keep paid while the page is improved, then retest |

Brand terms are a client decision; show the numbers and let them choose.

---

## Output format

```
## SEO quick wins: example.co.uk (Search Console, 1 Sep to 30 Nov 2026)

### Page-two queries (top 5 of 38)
| Query | Page | Impressions | Position | Fix |
| --- | --- | --- | --- | --- |
| boiler service cost | /boiler-servicing | 6,400 | 12.3 | Add a prices section, put "cost" in the H1 |

### Low click rate
| Page | Position | CTR | Site CTR at that position | New title (draft) |
| --- | --- | --- | --- | --- |
| /landlord-gas-safety | 3.1 | 2.0% | 7.5% | Landlord gas safety certificate from £59 · Leeds |

### Competing pages
- "combi boiler repair": /boiler-repair and /blog/combi-faults swap places. Keep /boiler-repair; link the blog post to it.

### Paid and organic
- "acme boilers" (brand): position 1, no competitor ads seen. £410/month on paid. Suggest a two-week test pausing brand in Bradford.
```
