<img src="assets/report.svg" width="100%" alt="Business Crew Fund: raise money only when the numbers say so">

<p>
<img src="https://img.shields.io/badge/free-MIT-7c3aed?style=flat-square" alt="MIT">
<img src="https://img.shields.io/badge/any-currency-6f675c?style=flat-square" alt="Any currency">
<img src="https://img.shields.io/badge/API%20keys-none-6f675c?style=flat-square" alt="No API keys">
<img src="https://github.com/Dhawansumit/business-crew-fund/actions/workflows/tests.yml/badge.svg" alt="tests">
</p>

## The short version

Eight Claude skills for raising money, starting with the question most founders skip: should you raise at all? If yes, they size the market, build a 36-month model, write a deck whose numbers check out, find investors who fit, draft intros and outreach you send yourself, rehearse the hard questions, explain the terms with the dilution maths, prepare the data room and write the monthly updates.

## How a raise goes

<img src="assets/journey.svg" width="100%" alt="First decide whether to raise, then model and deck, who fits, reach out, practise, terms and data room, monthly updates">

| When | You ask Claude | Skill | You walk away with |
|---|---|---|---|
| First | *"Should I raise money now?"* | `/biz-raise` | go, not yet or no, the amount and the reason |
| Then | *"Build my model"* | `/biz-model` | market size and 36 months: runway, break-even, unit economics |
| Then | *"Make the deck"* | `/biz-deck` | 10 to 12 slides, every number traced |
| Then | *"Which investors fit us?"* | `/biz-investors` | a ranked list with reasons and sources |
| Then | *"Ask for an intro"* | `/biz-intro` | a forwardable blurb and personal outreach drafts |
| Before calls | *"Grill me"* | `/biz-pitchprep` | hard questions, graded answers, a call plan |
| On a yes | *"Explain this term sheet"* | `/biz-close` | dilution maths, lawyer questions, a data room |
| Monthly | *"Write the investor update"* | `/biz-updates` | growth, runway, asks |

## Numbers, not hype

A real 36-month model and a real SAFE calculation:

```
$ biz.py model model.json

  HEADLINES
  revenue by year   Y1 ₹59,14,543   Y2 ₹2,17,35,329   Y3 ₹5,97,82,272
  break-even        month 10
  peak monthly burn ₹2,24,900
  lifetime value    ₹1,59,968 per customer  (13.3x the cost to win one)
```

```
$ biz.py terms safe --investment 25l --cap 5cr --discount 20 --round-pre 12cr --round-investment 3cr

SAFE (post-money cap)  (simplified estimate, not legal advice)
  at the cap              owns 5.00%
  at the discount         owns 2.60%
  after the priced round  owns 4.00%  (new money dilutes everyone by 20.00%)
```

`biz.py terms scan` flags the clauses to ask a lawyer about (preferences above 1x, full ratchets, long no-shops,
exploding deadlines), and `biz.py dataroom check` lists what is missing and what must never be in a data room.

## What's inside

| Skill | What it does |
|---|---|
| `/biz-raise` | Should you raise at all? Revenue, grants, loans, angels or funds, with a go, not yet or no and the right amount. |
| `/biz-model` | Market size with a source on every number, then a 36-month model: runway, break-even, unit economics, use of funds. |
| `/biz-deck` | A 10 to 12 slide pitch deck in your colours, with every number traced to your plan. Saves to PDF. |
| `/biz-investors` | Investors who fit your stage, sector, cheque size and country, ranked with reasons and a source link. |
| `/biz-intro` | Warm intro requests and short, personal outreach you send yourself, on an investor board with follow-ups. |
| `/biz-pitchprep` | Practise the hard questions with your own numbers, get graded answers and a plan for the call. |
| `/biz-close` | SAFEs, notes and priced rounds in plain English with the dilution maths, a term sheet scan, and your data room. |
| `/biz-updates` | A monthly investor update with growth and runway, plus a short version for investors who said not now. |

## Install

**In the Claude desktop app**

1. Copy this page's address: `https://github.com/Dhawansumit/business-crew-fund`
2. In Claude, open **Plugins**, then **Add**, then **Add marketplace**
3. Paste the address and click **Sync**
4. Click **Install** next to *Business crew fund*.

Typing `/plugin` into a normal chat does not work: use the Plugins screen, or Claude Code below.

**In Claude Code** (the terminal, or the Code tab in the desktop app)

```
/plugin marketplace add Dhawansumit/business-crew-fund
/plugin install business-crew-fund@business-crew-fund
```

Then type `/biz` once and answer a few questions about what you sell. Every Business Crew skill reads that profile.

## The rules it follows

1. Drafts only. You send every email, proposal and contract from your own account.
2. No payments created for you. It writes prices and terms; you invoice.
3. Honest numbers. No invented customers, results or market figures; estimates show their working.
4. Simulations are labelled. A simulated buyer panel is a rehearsal, never proof.
5. Cold email follows anti-spam basics: public business information, your real name and address, an easy opt-out.
6. Raising money stays private and one to one. Contracts and term sheets are drafts, not legal advice.

## Questions

**Will it tell me to raise?** Only if the numbers support it. Not yet and no are common, honest answers.

**Is the term sheet help legal advice?** No. It explains and does the maths, then lists questions for your lawyer.

**Does it email investors?** No. Outreach is private and one to one, and you send it yourself.

## Part of Business Crew

| Pack | For |
|---|---|
| [Hub](https://github.com/Dhawansumit/business-crew) | your profile, the guided path, the weekly review |
| [Validate](https://github.com/Dhawansumit/business-crew-validate) | test the idea before you spend |
| [Sell](https://github.com/Dhawansumit/business-crew-sell) | find, follow up, close |
| **Fund** | raise when the numbers say so |

All four share one profile, one sales board and one toolkit (`skills/biz/bin/biz.py`, plain Python, nothing to install).

---

MIT licence, see [LICENSE](LICENSE) · Drafts and analysis, not legal, tax or financial advice.
