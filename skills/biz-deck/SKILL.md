---
name: biz-deck
description: >-
  Writes the investor pitch deck from the saved plan and builds it into one
  HTML file in the brand colour: 10 to 12 slides in the order investors
  expect, from the title to the ask with use of funds. Checks every slide for
  length, traces every number back to the plan files, makes sure the use of
  funds adds up to 100%, and explains how to present it and save it as a PDF.
  Never puts traction on a slide that the founder has not got. Good for
  prompts like "pitch deck", "investor slides", "slides for my raise", "fix
  my slides", "review my deck", "turn my numbers into a deck", or after
  biz-model.
---

# biz-deck

**You get:** a 10 to 12 slide deck as one HTML file in your brand colour,
every check passed, ready to present or save as a PDF.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and the plan

`python3 ../biz/bin/biz.py profile --json`: use `business_name`,
`what_you_sell`, `sender_name`, `brand_color` and **Proof I can use**. No
profile? Run the `biz` skill's setup first. Then read
`~/.claude/business/plan/`: `market-size.md`, `model.md`, `ask.md`,
`competitors.md`, `pricing.md` and `team.md` if present. No `model.md` or
`market-size.md`? Run `biz-model` first: the deck's numbers come from there.

## 2. Fill the gaps, from the user only

Ask for what the files do not hold: the team (real names, roles, one line of
relevant experience each), traction (paying customers, revenue, pilots,
signed letters, waitlist counts) and why now. If there is no traction yet,
the slide says so plainly ("pre-revenue; 3 pilots start in March"), never a
rounded-up or borrowed figure.

## 3. Write the slides

| # | Slide | The point | From |
|---|---|---|---|
| 1 | Title | name, what it is in a line, the raise | profile, ask |
| 2 | Problem | who hurts, how often, what it costs them | market, buyers |
| 3 | Solution | what it does for them, not features | profile |
| 4 | Why now | the change that makes this possible today | user |
| 5 | Market | TAM, SAM, SOM with sources | market-size |
| 6 | Competition | the alternatives and the gap you fill | competitors |
| 7 | Business model | price, margin, lifetime value vs cost to win | pricing, model |
| 8 | Traction | real numbers only | profile, user |
| 9 | Go-to-market | the first channel and how it scales | user |
| 10 | Team | real people, why them | team |
| 11 | Financials | revenue by year, break-even, a projections note | model |
| 12 | The ask | amount, instrument, use of funds in % | ask, model |

Rules: one point per slide; under 40 words (the check's limit; 25 reads
better); numbers copied exactly as they appear in the plan files; no claim
of returns, valuation promises or "guaranteed"; projections labelled as the
founder's own. Slides are separated by a line with `---`, `# Title` on
slide 1, `## Heading` after, and a fenced `bar` block draws a chart:

````markdown
# Stockroom
Reorder software for independent pharmacies. Raising 300,000.
---
## The problem
Owners reorder by hand every evening and write off expired stock every month.
---
## The solution
Stockroom reads the till, drafts the wholesaler order and flags stock near expiry.
---
## Why now
Wholesalers take orders online and most independents run a cloud till.
---
## Market
TAM 25,032,000 a year. SAM 8,940,000. SOM 1,162,200 in 3 years.
---
## Competition
Spreadsheets are slow. Chain systems are built for head offices, not single shops.
---
## Business model
149 a month per pharmacy. Lifetime value 8,145, 9.1x the cost to win one.
---
## Traction
40 paying pharmacies, all from one county.
---
## Go-to-market
County by county through owner referrals, then wholesaler partnerships.
---
## Team
Aoife Byrne, founder: ten years running a pharmacy.
---
## Financials
```bar
Year 1 | 171,664
Year 2 | 437,950
Year 3 | 894,653
```
Break-even in month 25. Founder's own projections, not a forecast.
---
## The ask
300,000. Use of funds: product 45%, sales 35%, operations 10%, buffer 10%.
````

## 4. Build and fix

Set the brand colour once if the profile has none:
`python3 ../biz/bin/biz.py profile set brand_color "#0f7b6c"`.

```bash
python3 ../biz/bin/biz.py deck deck.md
```

It writes `~/.claude/business/deck.html` (use `--out` for another path).
Fix every FIX FIRST line before showing the deck:

- **not in your plan files**: the number has no source. Fix it at the source
  (`biz-model` updates the plan file) or take it off the slide. Never use
  `--no-trace` to make the warning go away. The trace matches the value
  only, so still check the unit and the year are right.
- **words**: cut to the single point; say the rest out loud.
- **use-of-funds percentages**: they must add up to 100%.
- **slide count**: merge or split to land on 10 to 12.

If the model changed after the deck was built, rebuild it.

## 5. Review, present, print

Read it once, quickly, as a busy investor would: can they
say what it is, who pays, how big, why you, and what you want? Present by
opening the file in a browser: arrow keys, space or a click move between
slides. For a PDF: open it in Chrome or Edge, Print, Save as PDF, landscape,
margins none, background graphics on. One slide a page.

## 6. Save and hand over

On the user's yes, save `~/.claude/business/plan/team.md` (the real people
and roles) if it is new, and log the deck path.

```
DECK READY
file        ~/.claude/business/deck.html (12 slides, brand colour #0f7b6c)
checks      words, numbers traced to plan files, use of funds 100%
traction    40 paying pharmacies (from the founder)
pdf         open in a browser, Print, Save as PDF, landscape, no margins
next        biz-investors to find who should see it, biz-pitchprep to rehearse
```

Ask: **"Happy with the deck, or shall we tighten a slide?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-deck --kind deck --summary "deck: ~/.claude/business/deck.html, 12 slides"`

## Never

- put a number on a slide that is not in the plan files
- invent or round up traction, customers, logos or quotes
- promise returns, a valuation or that the round will close
- list a team member, adviser or investor who has not agreed to be named
- hide a FIX FIRST line with `--no-trace`
