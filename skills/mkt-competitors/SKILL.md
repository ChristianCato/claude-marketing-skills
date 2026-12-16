---
name: mkt-competitors
description: Research what competitors are running and saying in paid media, using free sources: the Meta Ad Library (through the Meta Ads connector or the website), the Google Ads Transparency Center, Google Ads auction insights, SearchTheTrend, and Exa for their sites and positioning, plus Similarweb or Ahrefs if the team has them. Produces a side-by-side of offers, messages, formats and how long ads have run, and what to test in response. Use when pitching or onboarding a client, when auction insights show a new competitor, monthly for active clients, or when asked what competitors are doing.
---

# Competitors

The aim isn't a pile of screenshots. It's three questions answered with evidence: who are we up against in the auction, what are they offering and saying, and what should we test because of it. Ads that have run for months are the useful ones: advertisers keep paying for what works.

## How to use this skill

**What you need first:** the client's name, site and main products or roles, and the countries they advertise in. Ask who the client thinks its competitors are, then check that against the data, because the real auction competitors are often different.

Sources, all free:

| Source | Gives | How |
| --- | --- | --- |
| Google Ads auction insights | Who appears alongside the client in search, impression share, overlap and top-of-page rate | Google Ads MCP or Campaigns › Auction insights (per campaign) |
| Meta Ad Library | Every active Meta ad, start date, platforms, variations | Meta Ads connector `ads_library_search`, or facebook.com/ads/library |
| Google Ads Transparency Center | Search, display and YouTube ads by advertiser and region | adstransparency.google.com |
| SearchTheTrend | Ads, brands and creative mix across platforms | SearchTheTrend connector (`search_ads`, `get_brand_creative_mix`) |
| Exa | Competitors' pages, pricing, offers, reviews and press | Exa connector (free monthly credit) |
| Similarweb, Ahrefs | Traffic by channel, paid and organic keywords | Only if the team has an account |

---

## 1. Who's in the auction

- From auction insights, list the domains with the highest impression share and overlap, by campaign. Note anyone new in the last 30 days.
- A competitor with high "position above rate" on brand terms is bidding on the client's brand. Flag it; it may be a trademark matter for the client.

## 2. What they're running

For the top three to five, collect:
- **Offer:** price, discount, free trial, pay rate (recruitment), guarantees, delivery.
- **Message:** the main claim and the proof behind it.
- **Format:** video, static, carousel; aspect ratios; UGC or polished.
- **Age:** start date. Ads live for 60+ days are the ones to study. A burst of new ads usually means a launch or a test.
- **Landing page:** where the ads go and whether the page matches the ad.

Use Exa to read their landing and pricing pages and recent news. Quote briefly and link; don't copy their copy.

## 3. So what

- Where the client's offer is stronger, say it plainly in the ads.
- Where it's weaker, don't hide it: find the angle where the client wins (speed, location, service).
- Two or three concrete tests, each with the message, the format and the metric to judge it by.
- For a written brief for the client or a pitch, hand the findings to `marketing:competitive-brief`.

## Rules

- Public information only. Never sign up to a competitor's service under a false identity, click their ads to cost them money, or scrape behind a login.
- Note the date on everything; ad libraries change daily.

---

## Output format

```
## Competitors: Northline (UK, Meta and Google, checked 16 Dec 2026)

### In the auction (Google, last 30 days)
| Domain | Impression share | Overlap | Above us | New? |
| --- | --- | --- | --- | --- |
| fastfreight.co.uk | 34% | 41% | 52% | No |
| driverhub.com | 18% | 22% | 30% | Yes, from 21 Nov |

### What they run
| | Offer | Main message | Formats | Longest-running ad |
| --- | --- | --- | --- | --- |
| FastFreight | £16.50/hr, £1,000 joining bonus | "Home every night" | 9:16 video, UGC | Since 3 Aug (135 days) |

### Tests to run
1. Lead with "home every night" for the day-shift roles: Northline offers it but doesn't say it. Judge on CTR and cost per application.
```
