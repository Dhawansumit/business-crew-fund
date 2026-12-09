---
name: biz-model
description: >-
  Builds the two sets of numbers investors check first. The market size (the
  whole market, the part you can reach, the share you can win) with a source
  on every input, then a 36-month model from the founder's own assumptions:
  runway, break-even, peak burn, revenue by year, lifetime value against the
  cost to win a customer, payback, and a spending plan whose total matches
  the amount raised. Explains every number in plain words, flags weak unit economics,
  runs worst and best cases and exports a spreadsheet. Good for prompts like
  "market sizing", "how big could this get", "TAM", "financial projections",
  "investor model", "when do we stop losing money", "burn and runway",
  "LTV to CAC", or after biz-raise.
---

# biz-model

**You get:** a sourced market size and a 36-month model, each number
explained, the weak spots named, and both saved to the plan for the deck.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business

`python3 ../biz/bin/biz.py profile --json`: use `what_you_sell`, `customer`,
`price`, `currency` and `country`. No profile? Run the `biz` skill's setup
first. Reuse what exists in `~/.claude/business/plan/`: `market.md`,
`pricing.md`, `numbers.md` and `ask.md`.

## 2. Size the market, every input sourced

Three levels, each "buyers x what one buyer spends a year":

- **TAM**: everyone with the problem. Top-down from a public count: a
  statistics office, an official register, an industry body's report.
  Open the page and keep the link.
- **SAM**: the buyers you can actually reach with today's product, channel
  and geography. Build it up from the segment you sell to, not by cutting
  TAM by a guessed percentage.
- **SOM**: the share of SAM you aim to win in N years, with the reason (who
  switches, why, how you reach them). Cross-check it against the model: the
  customers in month 36 divided by SAM buyers should be close to the share.

Sources are a link, a named publication, or `assumption: <the reasoning>`.
Amounts with a suffix (25k, 1.5m, 5l, 2cr) go in quotes in JSON.

```json
{
  "tam": {"buyers": {"value": 14000, "source": "https://www.example.org/pharmacy-registers-2026 (all community pharmacies, both countries)"},
          "spend_per_year": {"value": 1788, "source": "assumption: 149 a month x 12, what our paying customers pay today"}},
  "sam": {"buyers": {"value": 5000, "source": "https://www.example.org/pharmacy-registers-2026 (single-owner shops only)"},
          "spend_per_year": {"value": 1788, "source": "assumption: same list price; chains buy centrally, so excluded"}},
  "som": {"share": {"value": 13, "source": "assumption: the model reaches 665 customers by month 36, 13% of 5,000"}, "years": 3}
}
```

```bash
python3 ../biz/bin/biz.py size size.json
```

Fix every FIX FIRST line (vague source, SAM above TAM, a share over 20%) and
run again until it prints READY. Read each figure back in one sentence. Say
how many inputs are assumptions; those are the first things to replace with
real data.

## 3. Gather the model's assumptions

Walk through each field in plain words and note where each number came from.

| Field | Plain meaning | Usually comes from |
|---|---|---|
| `starting_customers`, `starting_cash` | paying customers and cash today | the user only |
| `revenue_per_customer_month` | what one customer pays you a month (a marketplace uses what it keeps) | pricing |
| `gross_margin_pct` | what is left after the direct cost of serving them | biz-numbers |
| `cac` | sales and marketing spend to win one customer | past spend / customers won |
| `churn_pct_month` | share of customers who leave each month | history, or a stated guess |
| `new_customers_month1`, `new_customer_growth_pct` | new wins in month 1, and how fast that grows | recent months |
| `team` | each hire's monthly cost including employer costs, and start month | the hiring plan |
| `other_fixed_month` | rent, software, insurance, accounting | bills |
| `raise`, `raise_month`, `use_of_funds` | the round, when it lands, what it pays for | biz-raise |

**Never invent traction.** Starting customers and revenue come from the
user; zero is allowed. Guesses are fine when they are called guesses.
One-off costs have no field: spread them over a year in `other_fixed_month`.

## 4. Run it and explain it

```json
{"revenue_per_customer_month": 149, "gross_margin_pct": 82, "cac": 900, "churn_pct_month": 1.5,
 "new_customers_month1": 8, "new_customer_growth_pct": 5, "starting_customers": 40,
 "starting_cash": "45k", "other_fixed_month": 3500,
 "team": [{"role": "founder", "monthly": 4500, "start_month": 1},
          {"role": "engineer", "monthly": 6500, "start_month": 2},
          {"role": "sales lead", "monthly": 5000, "start_month": 4}],
 "raise": "300k", "raise_month": 2,
 "use_of_funds": {"product and engineering": "135k", "sales and marketing": "105k", "operations": "30k", "buffer": "30k"}}
```

```bash
python3 ../biz/bin/biz.py model model.json
python3 ../biz/bin/biz.py model model.json --scenarios
python3 ../biz/bin/biz.py model model.json --csv model.csv
```

Explain each headline in one line: revenue by year; **break-even** (the
first month with a profit; check in the CSV that later months stay
positive); **cash runs out** (the runway: that month minus the raise month;
if never, give the lowest cash point from the CSV); **peak monthly burn**;
**lifetime value** (gross profit per customer over their life) against the
cost to win one; **payback** (months of gross profit to earn back that cost).
Scenarios halve growth and raise churn by half (worst), or the reverse (best).

Flag weak unit economics plainly: lifetime value under 3x the cost to win a
customer (the model prints CHECK), payback over 12 to 18 months, a gross
margin that leaves little to pay for the team, or cash running out before
break-even. When cash runs out, show the levers (raise more, hire later,
lower the cost to win a customer, raise the price) and let the user choose.
Never change an assumption quietly to make the picture prettier.

The spending plan must total the amount raised; CHECK says how far off it is.

## 5. Save and hand over

On the user's yes, save `~/.claude/business/plan/market-size.md` (the three
levels, each input with its source, the SOM reason) and `plan/model.md` (the
assumptions with their sources, the headlines and the use of funds, numbers
written exactly as the toolkit printed them so the deck can trace them).
Label the model "the founder's own assumptions, not a forecast".

```
INVESTOR NUMBERS
market      TAM 25,032,000 / SAM 8,940,000 / SOM 1,162,200 a year, 3 of 5 inputs assumptions
revenue     Y1 171,664 / Y2 437,950 / Y3 894,653
runway      cash lasts all 36 months; break-even month 25; peak burn 19,112
per client  lifetime value 8,145, 9.1x the cost to win one; payback 7.4 months
funds       300,000: product 45%, sales 35%, operations 10%, buffer 10%
next        biz-deck to turn this into slides
```

Ask: **"Save these as your investor numbers, or change an assumption first?"**
Log it:
`python3 ../biz/bin/biz.py log add --skill biz-model --kind model --summary "model: break-even month 25, raise 300,000"`

## Never

- invent customers, revenue, a market statistic or a source
- present an assumption as a fact, or a projection as a promise
- tweak an input to hit a target without the user's yes
- hide a bad month, a short runway or weak unit economics
