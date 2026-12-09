---
name: biz-updates
description: >-
  Writes the monthly investor update from the month-end numbers: growth on
  last month for every metric, runway from cash and the average net burn,
  then a headline, the metrics, honest highlights and lowlights, specific
  asks and the runway. Also writes a short version for investors who said
  "not now" (headline numbers, two highlights, where the raise stands and an
  opt-out, with no cash or runway). Drafts only; the user sends. Good for
  prompts like "investor update", "monthly investor email", "update my
  backers", "shareholder update", "month-end numbers for investors",
  "investors who said later", or at the start of each month.
---

# biz-updates

**You get:** this month's investor update and, if needed, a short version
for "not now" investors, both checked, with the numbers worked out and the
drafts saved for the user to send.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and the readers

`python3 ../biz/bin/biz.py profile --json`: use `business_name`,
`sender_name`, `business_address` and `currency`. No profile? Run the `biz`
skill's setup first. Then see who reads which version:

```bash
python3 ../biz/bin/biz.py board list --board investors --stage committed
python3 ../biz/bin/biz.py board list --board investors --stage paused
```

Committed investors (and existing shareholders) get the full update. Paused
investors get the short one, but only those who said updates were welcome.
Never write to anyone at passed or who opted out.

## 2. Collect the month

Keep the same four to six metrics every month so trends are honest. Ask for:

- the month-end value of each metric (revenue, paying customers, churn...)
- cash in the bank at month end
- **net**: the month's operating result (money in from sales minus money
  out). Investment or loan money that arrived is not part of net.
- two or three highlights, at least one lowlight, and up to three asks

Add each month to `~/.claude/business/updates/metrics.json`; never fill a
missing number yourself:

```json
{"months": [
  {"month": "2026-09", "cash": 61200, "net": -8900, "metrics": {"revenue": 5960, "paying_pharmacies": 40, "churned": 0}},
  {"month": "2026-10", "cash": 52100, "net": -9100, "metrics": {"revenue": 6556, "paying_pharmacies": 44, "churned": 1}},
  {"month": "2026-11", "cash": 42600, "net": -9500, "metrics": {"revenue": 7301, "paying_pharmacies": 49, "churned": 1}}
]}
```

## 3. Work out the numbers

```bash
python3 ../biz/bin/biz.py update ~/.claude/business/updates/metrics.json
```

It prints each metric with its growth on last month, the cash, the average
net burn over the last three months and the runway in months. Add the
runway to this month to say "to about April 2027". For a metric that is a
percentage, describe the change in points yourself (2.8% to 2.4% is down 0.4
points). Runway under six months goes in the headline, with the plan.

## 4. Write the full update

Headline in one line, then numbers, highlights, lowlights (what went wrong
and what changed because of it), specific asks (a named type of intro, a
hire, a piece of advice), and runway with the raise status. (Fictional.)

```
Subject: Stockroom update, November 2026

Hi all,

Headline: 49 paying pharmacies, revenue up 11% on October, 4.6 months of runway.

Numbers
- Revenue: 7,301 (up 11%)
- Paying pharmacies: 49 (up 11%)
- Churned: 1
- Cash: 42,600; average net burn 9,167 a month; runway 4.6 months

Highlights
- Signed our first two pharmacies outside Galway
- Expiry alerts shipped; 31 pharmacies use them weekly

Lowlights
- One pharmacy left after a till integration bug; fixed, and we called every other user of that till

Asks
- Intros to owners of pharmacy groups with 3 to 10 shops
- Advice on hiring a first sales lead

Raise: we are talking to seed investors about 300,000. Happy to share more if you know someone who should see it.

Thanks,
Aoife
```

Check it: `python3 ../biz/bin/biz.py check email update.md`. Fix every FIX.
Send it with recipients hidden from each other (BCC) or one by one.

## 5. Write the short version

For paused investors only. Run the numbers without cash or runway:

```bash
python3 ../biz/bin/biz.py update ~/.claude/business/updates/metrics.json --short
```

One personal greeting per investor, the headline numbers, two highlights,
where the raise stands, one easy question and the opt-out. No cash, burn,
runway, lowlights or asks.

```
Subject: Stockroom, a quick November update

Hi Niamh,

You asked me to keep you posted, so here is the short version.

- Revenue up 11% on October; 49 pharmacies now pay
- Expiry alerts shipped; 31 pharmacies use them every week
- Signed our first two pharmacies outside Galway

We are still raising our 300,000 seed. Would a call in January make sense now?

Aoife Byrne, Stockroom, 12 Harbour Road, Galway, Ireland
Prefer not to get these? Reply no and I will stop.
```

Each must pass `python3 ../biz/bin/biz.py check cold short-niamh.txt`. After
the user sends it:
`python3 ../biz/bin/biz.py board note harbour --board investors --note "short update, November"`.
A reply showing interest goes to `biz-intro` to sort and book.

## 6. Save and hand over

On the user's yes, save `~/.claude/business/updates/2026-11.md` (and
`2026-11-short.md` for the short version).

```
INVESTOR UPDATE  November 2026
growth      revenue +11%, paying pharmacies +11% on October
runway      4.6 months at 9,167 average net burn: in the headline, with the plan
full        to 4 committed investors and shareholders, check READY
short       to 3 paused investors who asked for updates, check cold READY
next        biz-model if actuals have drifted from the plan, biz-intro for replies
```

Ask: **"Ready to send these yourself, or change a line first?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-updates --kind update --summary "November update: full to 4, short to 3"`

## Never

- send anything; the user sends from their own account
- flatter a figure, quietly skip a metric that fell, or hide the lowlights
- put cash, burn or runway in the short version
- write to anyone who passed or opted out
- count investment money as income, or promise any return
