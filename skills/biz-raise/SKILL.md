---
name: biz-raise
description: >-
  Decides whether to raise money at all, before any deck or investor list.
  Reads the profile and any saved numbers, asks about stage, revenue, growth,
  how much is needed and what for, and how much control the founder wants to
  keep. Compares every route honestly (growing from revenue, customer
  pre-payments, grants and public schemes, bank or revenue-based loans,
  friends and family, angels, accelerators, venture funds), gives a clear go,
  not yet or do not raise with the reason, and works out a sensible amount
  from the model's runway. Good for prompts like "should I raise", "do I need
  investors", "bootstrap or raise", "funding options", "how much money do I
  need", "grant, loan or equity", "is it time to raise", or "VC or not".
---

# biz-raise

**You get:** an honest verdict on raising (go, not yet, or do not raise), the
funding routes that fit compared side by side, an amount range worked out
from the runway, and a draft of the ask saved to the plan.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business

`python3 ../biz/bin/biz.py profile --json`: use `what_you_sell`, `customer`,
`stage`, `currency`, `country` and **Proof I can use**. No profile? Run the
`biz` skill's setup first. Then read, if they exist:
`~/.claude/business/plan/numbers.md`, `plan/model.md` and `plan/market-size.md`.

## 2. Ask what the saved files do not answer

One message, short questions:

- Stage: idea, first customers, or selling steadily?
- Revenue in each of the last three months, and how many paying customers?
- How much do you think you need, and exactly what would it pay for?
- What happens if you never raise: slower, or stuck?
- How much control do you want to keep? Are you fine with a board seat,
  monthly reporting and selling part of the company?
- Can customers pay up front (annual plans, deposits, pre-orders)?

Never fill in revenue or customer numbers yourself. "None yet" is a fine answer.

## 3. Compare the routes

Show only the rows that could work for this business, in this order:

| Route | You give up | Fits when | Watch out for |
|---|---|---|---|
| Grow from revenue | time | margins are healthy and growth can wait | slower than a funded rival |
| Customer pre-payments | a delivery promise | buyers already want it (annual plans, deposits) | you must deliver on the date |
| Grants and public schemes | paperwork | the work fits a published programme | slow decisions, strict reporting |
| Bank or revenue-based loan | repayments, sometimes a guarantee | steady revenue, money for stock or equipment | repayments start before growth |
| Friends and family | relationships | small amounts, early | write the terms down; only money they can lose |
| Angels | a slice of the company | early proof, a few hundred thousand or less | each angel is a separate yes |
| Accelerators | a slice plus months of time | first product, need a network | read the equity and the terms |
| Venture funds | a bigger slice, a board seat, a growth target | a large market and fast growth | they need a very large outcome |

For grants and public schemes, tell the user to check their own country's
official startup or small-business programmes (government, regional
development and innovation agencies). Do not name a scheme or an amount you
have not opened on an official page, and cite that page if you do.

## 4. Find the amount from the runway

The amount follows from the plan, not from a round number. If `plan/model.md`
exists (or after `biz-model`), run the same model with `"raise": 0` and no
`use_of_funds`:

```bash
python3 ../biz/bin/biz.py model noraise.json --csv noraise.csv
```

The lowest cash figure up to month 18 and up to month 24 is the hole the
money must fill (the CSV has every month). Add a cushion of about a third for
slow sales and late hires, then round to a clean ask. Check the worst case:

```bash
python3 ../biz/bin/biz.py model withraise.json --scenarios
```

Worst case should still not run out of cash before month 18. 18 to 24 months
of runway is typical because raising again takes six months or more. Without
a model, say the range is a rough estimate and send the user to `biz-model`.

## 5. Give the verdict

- **Do not raise** (equity): the business can grow from revenue, the money
  is for stock or equipment a loan can fund, the user wants full control, or
  the market is too small for an investor's return. Say which.
- **Not yet**: no paying customers or pilots, unknown unit economics, or no
  model. Name the proof that would flip it (for example, 10 paying customers
  and three months of retention).
- **Go**: real demand, a clear use that speeds growth, a hole revenue cannot
  fill in time, and a user who accepts dilution and reporting. Say which
  investor type fits: angels and loans suit a smaller market; venture funds
  only a very large one.

Always end with what would change the answer.

## 6. Save and hand over

On the user's yes, save `~/.claude/business/plan/ask.md`: the amount range
and the working, instrument options (an equity round, a convertible note, or
a simple agreement for future equity where that is standard; what is usual
differs by country, so the user confirms with a local lawyer), use of funds
by category with percentages, the milestones the money buys, and the line
"Securities rules differ by country; talk to a lawyer before you take money."

```
RAISE DECISION
verdict     go, with angels and a loan; the market is too small for venture funds
why         49 paying pharmacies, 11% monthly growth, hole of 222,031 by month 24
amount      about 270,000 to 300,000 (24 months of runway plus a third)
instead     check your country's official small-business and innovation programmes
next        biz-model to firm up the model, then biz-deck
```

Ask: **"Save this as your ask, or change the amount or the route?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-raise --kind decision --summary "raise: go, angels, about 270,000 to 300,000"`

## Never

- invent revenue, customers, growth or a market size
- name a grant, scheme or amount you did not read on an official page
- push equity when revenue, pre-payments or a loan would do the job
- promise that investors will say yes, or that anyone will make a return
- give investment or tax advice; send the user to a lawyer and an accountant
