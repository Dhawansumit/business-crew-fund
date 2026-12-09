---
name: biz-intro
description: >-
  Gets the founder in front of the investors on the board, one person at a
  time. Warm introductions first (a short request to the mutual contact plus
  a blurb they can forward), then personal cold emails to good fits: a real
  line about their portfolio or thesis, the traction in one line, the ask,
  an offer of the deck, the sender's name and address and an easy opt-out,
  each one checked before the user sees it. Tracks follow-ups on day 5 and
  12, sorts replies, and keeps the investor board current. Drafts only; the
  user sends from their own account. Good for prompts like "investor
  outreach", "ask for an introduction", "warm intro", "cold email a VC",
  "chase investors", "an investor replied", or after biz-investors.
---

# biz-intro

**You get:** intro requests and personal investor emails that pass the
checks, today's follow-ups, replies sorted into next steps, and the
investor board kept current.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and the board

`python3 ../biz/bin/biz.py profile --json`: use `sender_name`,
`sender_email`, `business_address`, `country` and **Proof I can use**. No
profile? Run the `biz` skill's setup first. No sender name or address? Ask:
cold emails need both. Then read `plan/ask.md`, `plan/model.md` and
`~/.claude/business/investors-research.md` (the hooks), and:

```bash
python3 ../biz/bin/biz.py board list --board investors
python3 ../biz/bin/biz.py due --board investors
```

Answer replies first, then follow-ups, then new outreach.

**Private and one to one.** Each message goes to one named person. Never a
mass mailing, a newsletter to investors or a public post offering shares.
Securities rules differ by country; talk to a lawyer before you take money.
Anti-spam rules differ too: check your country's rules.

## 2. Warm intros first

For every investor with a warm path, draft two pieces: a short note asking
the contact if they are happy to introduce you (no pressure, easy to
decline), and a blurb under 80 words they can forward as it is: what you do,
the traction in one line, the amount, and why this investor. (Fictional.)

```
Subject: Intro to Niamh Kelly at Harbour Seed?

Hi Ciara,

Would you be open to introducing me to Niamh Kelly at Harbour Seed Partners? Below is a short note you can forward as it is.

---
Aoife Byrne runs Stockroom, reorder software for independent pharmacies. 49 pharmacies pay 149 a month, up from 40 in September. She is raising 300,000 and thought Niamh might be interested given the Tillbox round. Happy to connect you both if useful.
---

No pressure at all if it is not a fit.

Aoife
```

Check it with `python3 ../biz/bin/biz.py check email intro.txt`. Once the
user has sent it:
`python3 ../biz/bin/biz.py board move harbour intro-asked --board investors --next-date 2026-12-16 --next-step "check whether Ciara forwarded it"`

## 3. Cold emails to good fits

Only investors without a warm path, at an address their firm publishes for
pitches. Under 120 words, in this order:

1. **one personal line**: a real, specific fact from their public record
   (the hook from the research, link checked). No flattery ("big fan",
   "impressive portfolio"); no hook means no cold email, find an intro.
2. **what you do** in one plain sentence
3. **traction** in one line, real numbers only
4. **the ask**: a short call, and an offer to send the deck (offer it; do
   not attach it or add a tracking link)
5. **sign-off**: name, business, business address, and an opt-out line

```
Subject: Stockroom: reorder software for independent pharmacies

Hi Niamh,

Your note on the Tillbox seed round said small retailers lose more to bad stock than to rent. Independent pharmacies are the sharpest case of that.

Stockroom reads the till and drafts the evening wholesaler order. 49 pharmacies pay 149 a month, up from 40 in September.

We are raising 300,000 to cover the next 18 months. Would a 20-minute call in January suit you? Happy to send the deck first.

Aoife Byrne, founder, Stockroom
12 Harbour Road, Galway, Ireland
Not for you? Reply no and I won't follow up.
```

Every draft must pass `python3 ../biz/bin/biz.py check cold email.txt` with
READY before the user sees it. Keep to about 20 a day so each one stays
personal. The user sends each from their own account, then:
`python3 ../biz/bin/biz.py board move atlantic contacted --board investors --note "cold email sent"`

## 4. Follow-ups: day 5 and day 12, two at most

`due --board investors` lists who is due. Each follow-up replies in the same
thread, is two or three lines, adds one real piece of news (a new customer
count, a launch) and repeats the easy ask. It carries the address and opt-out
too, so run `check cold`. After the user sends it:
`python3 ../biz/bin/biz.py board followed-up atlantic --board investors --note "follow-up 1: 51 pharmacies now"`

Stop at the first reply, after two follow-ups, or after 30 days. An out of
office is not a reply: hold the follow-up until they are back.

## 5. Sort the replies

| They said | Do this | Board |
|---|---|---|
| interested | offer two times; the user sends the invite from their own calendar | `board move ID call --board investors --next-date 2026-12-18 --next-step "first call"` |
| a question | answer from the plan files only, never a new number | `board move ID replied --board investors --next-date ... --next-step "answer"` |
| not now | thank them, ask if a short update every month or two is welcome | `board move ID paused --board investors --next-date 2027-03-01 --next-step "short update"` |
| no, or opt out | thank them once, never contact again | `board move ID passed --board investors --note "reason"` |

Paused investors who said yes to updates go on the short update list for
`biz-updates --short`. Put follow-ups in the calendar with
`python3 ../biz/bin/biz.py ics --board investors`, and see the raise so far
with `python3 ../biz/bin/biz.py forecast --board investors`.

## 6. Hand over

```
INVESTOR OUTREACH
warm        3 intro requests drafted (blurbs checked)
cold        9 emails drafted, all READY in check cold
follow-ups  2 due today, drafted
replies     1 call to book, 1 not now (paused to March), 1 passed
calendar    ~/.claude/business/investor-followups.ics
next        biz-pitchprep before the first call
```

Ask: **"Are these sent? Shall I update the investor board?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-intro --kind outreach --summary "3 intro requests, 9 cold emails, 2 follow-ups"`

## Never

- send anything; the user sends each message from their own account
- write a mass mailing, a public offer of shares or anything promising returns
- invent a personal line, a mutual contact, traction or a number in a reply
- guess an email address or use one the firm did not publish
- follow up after a reply, a no, an opt-out, two follow-ups or 30 days
- log a message as sent before the user confirms it
