---
name: mkt-pacing
description: Check spend against each client's monthly budget across Google Ads, Meta and other platforms, project the month-end figure, and flag accounts that will underspend or overspend, with the daily budget needed to land on target. Works from the Google Ads MCP, the Meta Ads connector, Windsor.ai or exports, and can run on a schedule. Use on Mondays and mid-month, before month end, when a client changes budget, or when asked whether accounts are on budget.
---

# Pacing

Underspend loses the client results they paid for; overspend loses the agency the client's trust. Both are found by doing the same sum every week, before it's too late to fix.

## How to use this skill

**What you need first:** the monthly budget per client and platform (from the media plan or the team's budget sheet), and spend month to date per campaign. Spend comes from the Google Ads MCP (`campaign` with `metrics.cost_micros`, segmented by date), the Meta Ads connector, Windsor.ai (one query across platforms), or exports. If budgets live in a spreadsheet on Google Drive, read it from there.

1. Get budgets and spend to yesterday (today is incomplete).
2. Do the sums in section 1 for each client and platform.
3. Flag using section 2 and draft the budget changes. Change nothing without a yes.

---

## 1. The sums

For each client and platform, with D = days elapsed to yesterday and N = days in the month:

- **Target to date** = monthly budget × D ÷ N
- **Pace** = spend to date ÷ target to date (100% is on track)
- **Projected month end** = spend to date + (average daily spend over the last 7 days × days left). Use the last 7 days, not the month average, so a budget change last week counts.
- **Daily budget to land on target** = (monthly budget − spend to date) ÷ days left

Adjust for known changes: a campaign starting or ending mid-month, a flighted plan with uneven weeks, or a client who wants the budget front-loaded. Use the plan's own phasing if it has one.

**Google Ads daily budgets:** Google can spend up to twice the daily budget on a given day, but won't charge more than the daily budget × 30.4 across a month. So a single heavy day isn't overspend; a projection over the monthly cap is.

**Meta:** lifetime budgets pace themselves to the end date; check the end date is right. Daily budgets behave like Google's (Meta can spend up to 75% over on a given day, within a weekly limit of 7 × the daily budget).

## 2. Flags

| Pace | Flag | Usually means |
| --- | --- | --- |
| Under 85% | Underspending | Limited by targets (tCPA set too low), disapproved ads, narrow audiences, budget cut and not restored, campaign paused |
| 85–110% | On track | |
| Over 110% | Overspending | Budget raised and not lowered, a new campaign added, PMax or broad expanding |

- For every flag, look for the cause before suggesting a new budget: a 60% pace caused by a disapproved ad needs the ad fixed, not more budget.
- In the last 5 days of the month, tighten the bands: small daily changes can't fix a big gap, so say what's realistic.
- Shared budgets and portfolio strategies: pace the shared budget, not the campaigns in it.

## 3. Running it on a schedule

Pacing is the job worth automating. A scheduled task can run this skill every Monday and on the 15th and post the table to the team. Keep it read-only: the scheduled run drafts the changes, and a person applies them.

---

## Review output format

```
## Pacing: 16 Dec (day 15 of 31, data to yesterday)

| Client | Platform | Budget | Spent | Pace | Projected | Daily to land | Flag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Northline | Google | £12,000 | £4,180 | 72% | £9,020 | £489 (now £300) | Under |
| Northline | Meta | £4,000 | £1,950 | 101% | £4,060 | £128 | On track |
| Brightcare | Google | £6,000 | £3,720 | 128% | £7,310 | £143 (now £250) | Over |

### Causes
- Northline Google: "Drivers – Generic" limited by tCPA £22 (actual £31); 2 ads disapproved since 9 Dec
- Brightcare Google: daily budget raised to £250 on 2 Dec for a push that ended 8 Dec

### Drafted, waiting for a yes
- Brightcare: lower "Care – Generic" daily budget from £250 to £143
- Northline: fix the 2 disapprovals, then raise tCPA to £28
```
