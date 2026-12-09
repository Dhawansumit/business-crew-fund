---
name: biz-investors
description: >-
  Builds a short, ranked list of investors who actually fit the raise: right
  stage, right sector, a cheque that suits the ask, investing where the
  business is, a relevant deal recently, and ideally someone who can
  introduce you. Uses public sources only (fund websites, public portfolio
  pages, press, public filings where the country publishes them, accelerator
  and angel-network pages), gives each one a fit score out of 100,
  explains it and links where every fact came from, and puts the good fits on the investor board. Good for
  prompts like "investor list", "which funds fit us", "angels for my
  startup", "who backs companies like mine", "investor research", "target
  investors", or after biz-deck.
---

# biz-investors

**You get:** 15 to 40 investors ranked by fit, each with a score, the
reasons, a source link and a real hook for the first message, and the best
ones on your investor board.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and the raise

`python3 ../biz/bin/biz.py profile --json`: use `what_you_sell`, `customer`,
`stage`, `country` and `currency`. No profile? Run the `biz` skill's setup
first. Read `~/.claude/business/plan/ask.md` (amount, instrument, investor
type from `biz-raise`) and `plan/market-size.md`. No ask yet? Run `biz-raise`.
See who is already tracked so nobody is added twice:

```bash
python3 ../biz/bin/biz.py board list --board investors
```

## 2. Define the fit

Agree five things with the user before searching:

- **stage**: idea, pre-seed, seed, later
- **sector words**: two to four, the way investors describe them
  ("pharmacy software", "retail tech", "B2B SaaS for small business")
- **cheque range**: a lead usually puts in a third to a half of the round,
  angels much less; say both
- **geography**: where the business is registered and sells
- **investor types**: from the raise decision (angels, angel networks,
  accelerators, seed funds, sector funds)

## 3. Research, public sources only

Good places to look:

- fund websites: thesis, portfolio, team pages, the published pitch address
- public portfolio pages and investors' own public writing (blogs, talks)
- press and news of rounds in this space in the last 24 months: who raised,
  who led, how much (these comparable companies point to the right investors)
- public filings where the user's country publishes share issues or
  offering notices
- accelerator cohort pages and angel-network member pages

Open every page you cite and keep the link. Never log in anywhere, never
scrape LinkedIn or anything behind a login, never guess an email address
(use only an address or form the firm publishes for pitches; otherwise the
route is a warm intro), and never record phone numbers or home addresses.

## 4. Score each investor (0 to 100)

| Part | Points | Full marks when |
|---|---|---|
| sector or thesis | 25 | their stated focus or portfolio matches your words |
| stage | 20 | they write cheques at your stage (half if one stage off) |
| cheque fit | 20 | their usual cheque sits inside your range (half if within 2x) |
| recent relevant deal | 15 | a deal in your space in the last 12 months (8 if 12 to 24) |
| geography | 10 | they invest where you are |
| warm path | 10 | someone the user knows can introduce you |

Then two hard checks: they backed a **direct competitor** (flag it and cap
the score at 40: they may not take the meeting, or may learn your plans),
or they say they are **not making new investments** (leave them out).

Each row also gets a **hook**: one real, specific fact for the first line of
the message (a deal they led, something they wrote), with its link. No hook
found? Leave it blank: `biz-intro` will not invent one.

## 5. Show the ranked list

Quality over volume: 15 to 40 rows. A long list of weak fits wastes the
founder's best weeks. (Fictional example.)

| Score | Investor | Type | Cheque | Why | Source |
|---|---|---|---|---|---|
| 86 | Niamh Kelly, Harbour Seed Partners | seed fund | 100,000 to 250,000 | B2B software, seed, Ireland, led a retail-tech round in 2026; no warm path | harbourseed.example/portfolio |
| 71 | Atlantic Angels | angel network | 10,000 to 50,000 | early stage, local, health retail interest; the founder's accountant is a member | atlanticangels.example/members |
| 38 | Northgate Capital | seed fund | 250,000 to 1m | backed a direct competitor in 2025: capped | northgate.example/portfolio |

Go through the top ten with the user, explain why each one fits, and
confirm every fact you will quote. The user picks who to approach.

## 6. Put the good fits on the board

For each investor the user picks, use the usual cheque as the value:

```bash
python3 ../biz/bin/biz.py board add --board investors --company "Harbour Seed Partners" --name "Niamh Kelly" --role partner --stage researching --value 150000 --source "https://harbourseed.example/portfolio" --note "fit 86; hook: led the Tillbox retail-tech seed, 2026"
python3 ../biz/bin/biz.py board list --board investors
```

Add `--email` only for an address the firm publishes for pitches.

## 7. Hand over

On the user's yes, keep the full table (score, reasons, hook, links) in
`~/.claude/business/investors-research.md` for the next skills.

```
INVESTOR LIST
researched  34 investors from public pages, 26 kept
board       18 added at researching (12 angels, 6 funds)
top fit     Harbour Seed Partners (86), Atlantic Angels (71, warm path)
skipped     3 backed a competitor, 2 not investing now, 3 wrong stage
next        biz-intro: warm intros first, then personal cold emails
```

Ask: **"Add these 18 to your investor board?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-investors --kind research --summary "26 investors ranked, 18 on the board"`

## Never

- log in anywhere, scrape LinkedIn or read anything behind a login
- guess or construct a personal email address, or store phone numbers or
  home addresses
- invent an investor, a deal, a cheque size or a hook
- add a row without a public source link
- promise that a high score means a cheque; a fit is only a reason to ask
