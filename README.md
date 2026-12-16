<img src="assets/mascot.svg" alt="The marketing analyst: a dark green tile in a waistcoat and amber tie, holding a report card with rising bars" width="150" align="right">

# <img src="assets/logo.svg" alt="" width="40" align="top"> Claude marketing skills

Claude Code skills for agency PPC, SEO and client work. They cover the jobs that come round every week: is each client on budget, what did broad match buy, what's wrong in this account, what should we bid on, what are competitors running, can this video be a Reel by this afternoon, and what goes in Friday's report.

Everything runs on free tools. Google's own Ads and Analytics servers, a Search Console server, Exa for web research and FFmpeg for video, plus the connectors the team already has (Meta Ads, Windsor.ai, Specwell, SearchTheTrend, Canva, Adobe). The skills read and draft; a person approves anything that touches a live account or goes to a client.

Recruitment landing pages, apply flows and tracking after the click are covered by [claude-ppc-skills](https://github.com/ChristianCato/claude-ppc-skills). Page design and copy by [claude-ui-skills](https://github.com/ChristianCato/claude-ui-skills).

**[See the skills and the weekly playbook →](https://christiancato.github.io/claude-marketing-skills/)**

## The skills

| | Skill | Does |
| --- | --- | --- |
| **Start here** | [`mkt-start`](skills/mkt-start/SKILL.md) | Works out the job, checks which connectors are live, and runs the right skills in order |
| PPC | [`mkt-account-audit`](skills/mkt-account-audit/SKILL.md) | Google Ads and Meta inside the platform: conversions, bidding against volume, budgets, structure, Quality Score, PMax and Advantage+, scored out of 100 |
| PPC | [`mkt-search-terms`](skills/mkt-search-terms/SKILL.md) | Wasted spend by theme, negatives at the right level and match type, converting terms to add |
| PPC | [`mkt-pacing`](skills/mkt-pacing/SKILL.md) | Spend against budget per client and platform, month-end projection, the daily budget to land on target |
| PPC and SEO | [`mkt-keywords`](skills/mkt-keywords/SKILL.md) | Keyword lists from search terms, Search Console, Keyword Planner and Trends, grouped by intent, ready for Specwell |
| SEO | [`mkt-seo-wins`](skills/mkt-seo-wins/SKILL.md) | Page-two queries, low click rates, pages competing for one query, drops, and where paid and organic overlap |
| Research | [`mkt-competitors`](skills/mkt-competitors/SKILL.md) | Auction insights, the Meta Ad Library, Google's Transparency Center and Exa: who's bidding, what they offer, what to test |
| Creative | [`mkt-ad-creative`](skills/mkt-ad-creative/SKILL.md) | FFmpeg commands for 9:16, 4:5, 1:1 and 16:9 versions, cut-downs, captions, loudness and export, checked against Specwell specs |
| Clients | [`mkt-client-report`](skills/mkt-client-report/SKILL.md) | Weekly or monthly report: on target or not, what changed and why, what was done, what's next |

Where a marketing plugin skill already does the job, the skills hand over to it instead of repeating it: `marketing:campaign-plan` for plans, `marketing:seo-audit` for technical SEO, `marketing:competitive-brief` for a written brief, `marketing:performance-report` for general reporting.

## Day to day

| When | Ask Claude | Runs |
| --- | --- | --- |
| Monday morning | "/mkt-pacing for all clients, data to yesterday." | `mkt-pacing` |
| Monday morning | "Search terms for the last 7 days on Brightcare. Find the waste." | `mkt-search-terms` |
| CPA has crept up | "Audit the Brightcare Google Ads account against a £45 CPA." | `mkt-account-audit` |
| New campaign or location | "Build keywords for boiler servicing in Leeds and Bradford." | `mkt-keywords` |
| Client sends a landscape video | "Make Reels, feed and square versions, 15 seconds, captioned." | `mkt-ad-creative` |
| Pitch or onboarding | "What are their competitors running on Meta and Google?" | `mkt-competitors` |
| Organic traffic dropped | "Why did organic clicks fall in November?" | `mkt-seo-wins` |
| Paying for brand terms | "Which paid terms do we already rank first for?" | `mkt-seo-wins` |
| Friday | "Weekly update for Northline against target." | `mkt-client-report` |
| Not sure | "/mkt-start" and describe the problem | `mkt-start` picks |

You don't have to name the skills; Claude picks them when a request fits. [PLAYBOOK.md](PLAYBOOK.md) lays out the whole week, the monthly jobs and onboarding a new client.

## Connectors

All free. [CONNECTORS.md](CONNECTORS.md) has the setup commands, the cost and what each one can read or change.

| Tool | For | Can change things? |
| --- | --- | --- |
| Google Ads MCP (Google's own) | Accounts, search terms, auction insights, spend | Negatives, labels and assets, unless switched off. The setup in CONNECTORS.md makes it read-only |
| Google Analytics MCP (Google's own) | Sessions, key events, revenue | No |
| Search Console MCP (community, MIT) | Queries, pages, positions | No, by default |
| Exa | Competitor pages, offers, news | No |
| FFmpeg | Ad video and images | Local files only |
| HyperFrames | Short motion ads | Local files only |
| Meta Ads, Windsor.ai, Specwell, SearchTheTrend, Canva, Adobe | Already connected | Meta Ads can change campaigns and budgets; the skills only draft |

When a connector isn't set up, each skill says which export to ask for instead, so nothing is blocked on setup.

## Install

**As a plugin**, inside Claude Code:

```
/plugin marketplace add ChristianCato/claude-marketing-skills
/plugin install marketing-skills@claude-marketing-skills
```

**By hand.** Copy the folders into your personal skills folder so they work in every project:

```bash
git clone https://github.com/ChristianCato/claude-marketing-skills
cp -r claude-marketing-skills/skills/* ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/ChristianCato/claude-marketing-skills
Copy-Item -Recurse claude-marketing-skills\skills\* $env:USERPROFILE\.claude\skills\
```

Restart Claude Code afterwards so it picks them up.

## What comes back

Each skill ends the same way: what it looked at, what it found with the money attached, what's drafted and waiting for a yes, and what needs the client.

```
## Search terms: Brightcare (17 Nov to 16 Dec)

Visible terms cover 81% of search cost (£9,870 of £12,190).
Waste found: £1,120 (9% of spend), 6 themes.

| Theme | Example terms | Clicks | Cost | Conv. | Negative (level, match) |
| --- | --- | --- | --- | --- | --- |
| training | "care certificate course free" | 188 | £402 | 0 | course, training (account, broad) |

### Keywords to add
- [live in carer agency] exact, "Live-in care" (9 conv., £31 CPA)

### Waiting for a yes
- 14 negatives across 6 themes
- 3 new exact keywords
```

## Ground rules

- Read first, change second. Changes to a live account need a yes in the chat, every time.
- Money in the account's currency, with the dates on every number.
- No passwords or API keys in the chat. Connectors sign in through the browser.
- Client data stays inside the team unless someone decides otherwise.

## Make them yours

Each skill is one Markdown file, and every rule in it is a default. Change the pacing bands, the audit's point values or the report layout to suit the team, or keep a copy per client.

```
claude-marketing-skills/
├── .claude-plugin/     plugin.json, marketplace.json
├── skills/
│   ├── mkt-start/
│   ├── mkt-account-audit/
│   ├── mkt-search-terms/
│   ├── mkt-pacing/
│   ├── mkt-keywords/
│   ├── mkt-seo-wins/
│   ├── mkt-competitors/
│   ├── mkt-ad-creative/
│   └── mkt-client-report/
├── CONNECTORS.md       setup, cost and risks for each tool
├── PLAYBOOK.md         the weekly rhythm
└── index.html          the site
```

---

Checked in December 2026. Platforms and tools change; if a rule or a setup step is out of date, open an issue.

[Christian Cato](https://github.com/ChristianCato). MIT licence.
