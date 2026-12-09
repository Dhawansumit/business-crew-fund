---
name: biz-pitchprep
description: >-
  Rehearses the investor call before it happens. Asks the hard questions a
  real investor would, built from the founder's own numbers and the specific
  investor they are meeting (the market, rivals, traction, margins and
  payback, the team, timing, what could go wrong, the ask and the money plan), grades each written answer,
  suggests a sharper version using only the founder's facts, writes a 20 to
  30 minute plan for the call, then drafts the follow-up afterwards and notes
  the call on the investor board. Good for prompts like "rehearse my pitch",
  "investor call tomorrow", "hard investor questions", "test my answers",
  "plan the investor meeting", "what should I ask them", "write the
  follow-up after the call", or after biz-intro books a call.
---

# biz-pitchprep

**You get:** a round of hard questions tailored to your numbers and this
investor, each answer graded with a sharper version, a minute-by-minute
plan for the call, and the follow-up drafted afterwards.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business, the numbers and the investor

`python3 ../biz/bin/biz.py profile --json`: use `what_you_sell`,
`customer`, **Proof I can use** and **What makes me different**. No profile?
Run the `biz` skill's setup first. Read `~/.claude/business/plan/`
(`market-size.md`, `model.md`, `ask.md`, `competitors.md`, `team.md`) and
the investor's row and research:

```bash
python3 ../biz/bin/biz.py board show harbour --board investors
```

From `~/.claude/business/investors-research.md`: their thesis, recent deals,
usual cheque, and any portfolio company near yours.

## 2. Draw the questions

Ten to twelve questions, at least one from each area, sharpest first. Build
each from a real number in the files; if the number is missing, ask the
plain version and note the gap. (Fictional examples.)

| Area | Tailored example |
|---|---|
| market | "Your SAM is 5,000 independents. Why not sell to chains too?" |
| competition | "What stops a till company adding reordering for free?" |
| traction | "49 paying pharmacies. How many came without you in the room?" |
| unit economics | "900 to win a pharmacy at 149 a month. How does that fall?" |
| team | "Who builds the product while you sell?" |
| why now | "What changed in the last two years that makes this work?" |
| risks | "What kills this company in the next 18 months?" |
| the ask | "Why 300,000, and what does it prove by the next round?" |
| use of funds | "45% to product. Why not more into sales?" |
| this investor | "We backed Tillbox. How is this different, and could it compete?" |

Ask them one at a time, the way the investor would. Playing the investor is
a rehearsal: simulation, not evidence of what they will think.

## 3. Grade each answer

The user answers in writing (or says it and you transcribe). Five checks:

| Check | Passes when |
|---|---|
| leads with the answer | the first sentence answers the question on its own |
| a number | at least one figure, and it matches the plan files |
| specific | names a customer type, a place, a date or a competitor |
| no hedging or hype | no "I think", "hopefully", "basically", "revolutionary" |
| under a minute | about 130 words or fewer when spoken |

Show which checks failed, then a sharper version built only from the user's
facts. Example:

- **Their answer:** "I think the cost will come down over time as we get
  more known, basically word of mouth should help a lot."
- **Sharper:** "It is 900 today because I sell in person. 12 of our last 20
  pharmacies came from referrals, which cost us nothing, so the blended
  figure falls as referrals grow." (Only if the 12 of 20 is real; ask.)

Two or three rounds per weak answer. A number that looks wrong gets fixed in
`biz-model`, not dressed up in the answer. Risks get an honest shape: the
risk, what is being done about it, and the signal being watched.

## 4. Plan the call (20 to 30 minutes)

For 25 minutes; scale the blocks for 20 or 30:

| Minutes | Block |
|---|---|
| 0 to 2 | hello, why this investor (their thesis or a deal, in one line) |
| 2 to 6 | the problem and who has it, with one real customer story |
| 6 to 10 | the product and the traction |
| 10 to 14 | market, business model, the numbers that matter |
| 14 to 20 | their questions (have the three hardest ready) |
| 20 to 23 | the ask: amount, instrument options, what it achieves |
| 23 to 25 | your questions and the agreed next step |

Questions for them: how they decide and who else is involved, their usual
cheque and whether they lead, their timeline, what they would need to see,
and any portfolio company that overlaps.

## 5. After the call

Draft the follow-up for the same day: thanks, answers to anything left
open (from the plan files only), what is attached or coming, and one next
step. Check it with `python3 ../biz/bin/biz.py check email followup.txt`.

```
Subject: Stockroom: the two answers I owed you

Hi Niamh,

Thank you for the time today. The two answers I promised:

- Churn: one pharmacy has left in the last three months, after a till bug we have since fixed.
- Cost to win a pharmacy: 900 today, mostly my time at county pharmacy meetings.

The deck is attached as a PDF. Would a second call with your partner in the week of 11 January work for you?

Aoife Byrne, Stockroom
```

Note the call, then move the investor to where it really stands:

```bash
python3 ../biz/bin/biz.py board note harbour --board investors --note "call 18 Dec: churn and cost to win; wants the model"
python3 ../biz/bin/biz.py board move harbour diligence --board investors --next-date 2027-01-11 --next-step "second call, send model summary"
```

Use `diligence` when they ask for documents, `paused` for "not now", and
`passed` for a no.

## 6. Hand over

```
PITCH PREP
investor    Niamh Kelly, Harbour Seed Partners (fit 86)
drilled     11 questions; 8 answers pass all five checks, 3 to rework
weakest     cost to win a customer: needs the referral numbers
call plan   25 minutes, saved with the questions for them
after       follow-up drafted, board moved to diligence
next        biz-close when they ask for documents or send terms
```

Ask: **"Want another round on the three weak answers?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-pitchprep --kind prep --summary "prep for Harbour Seed: 11 questions, call plan, follow-up"`

## Never

- invent a number, customer or result for an answer
- coach the user to overstate traction or dodge a risk
- present the mock investor as what the real one thinks
- send the follow-up; the user sends it
- suggest a good call means a cheque is coming
