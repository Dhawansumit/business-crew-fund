---
name: biz-close
description: >-
  Helps close the round once an investor is serious. Part one explains the
  deal in plain English: what the instrument is, the maths of a capped
  agreement, a convertible note or a priced round (ownership at the cap or
  the discount, dilution, how a new option pool lowers the real pre-money,
  the cap table after), and a scan of a pasted term sheet with every flag
  turned into a question for the lawyer. Part two builds the data room
  locally, checks what is missing or out of date, lists what must never be
  in it, and says what to share now and what after a term sheet. Not legal
  advice; nothing is signed, uploaded or shared. Good for prompts like "they
  sent a term sheet", "explain these terms", "how much will I own",
  "dilution", "valuation cap", "cap table", "data room", "due diligence", or
  after biz-pitchprep.
---

# biz-close

**You get:** the terms in plain English with the ownership maths, a list of
questions for your lawyer, and a local data room with a checklist and an
index. **Not legal advice. Have a qualified lawyer review everything before
you sign.**

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and the deal

`python3 ../biz/bin/biz.py profile --json`: use `country`, `currency` and
`business_name`. No profile? Run the `biz` skill's setup first. Read
`~/.claude/business/plan/ask.md`, then ask: which investor, which
instrument, the amount, the cap or valuation, any discount, the option pool,
and the shares in issue today (with who holds them). Say which part runs:
**terms** (steps 2 to 4), **data room** (steps 5 to 7), or both.

## 2. Name the instrument in plain English

- **Priced round**: investors buy new shares at a price set by an agreed
  valuation. Clear ownership now; more legal work.
- **Convertible note**: a loan that turns into shares at the next priced
  round, usually with interest, a cap and a discount.
- **Capped agreement for future equity**: money now, shares later at the cap
  or the discount, with no interest or repayment date. In the US the common
  form is the SAFE. Other countries have their own standard forms, and some
  instruments do not work the same under local company or tax law. **Confirm
  with a local lawyer what is standard where the company is registered.**

The **cap** is the highest valuation the investment converts at. The
**discount** is a cut on the next round's price. The investor gets
whichever gives them more shares.

## 3. Do the maths

```bash
python3 ../biz/bin/biz.py terms safe --investment 300k --cap 3m --discount 20 --round-pre 6m --round-investment 1.5m
python3 ../biz/bin/biz.py terms note --investment 300k --cap 3m --discount 20 --interest 8 --months 18 --round-pre 6m --round-investment 1.5m
python3 ../biz/bin/biz.py terms round --pre 2.4m --investment 600k --pool 10 --shares 1000000 --holders "Aoife=900000,early angel=100000"
```

In this example the capped agreement owns 10.00% at the cap against 6.25% at
the discount, so it converts at the cap, and 8.00% after the next round's
new money. In the priced round, a 10% pool created before the money comes in
drops the real pre-money from 2,400,000 to 2,100,000 and the founder to
63.00%. Run it again with `--pool 0` (72.00%) or a higher cap to show what
each counter-ask is worth. These are simplified estimates: the lawyer's cap
table is the real one, and other agreements in the round change the result.

## 4. Scan the term sheet and build the lawyer's list

Save the pasted text as a file, then:

```bash
python3 ../biz/bin/biz.py terms scan term-sheet.txt
```

Explain each ASK YOUR LAWYER flag in one plain sentence, then turn it into a
question, for example: "The preference is 2x participating. Can we get 1x
non-participating, which is the usual market term?" The scan only knows
common phrasings, so also read the whole text yourself for an option pool
counted inside the pre-money, a no-shop period, most-favoured-nation or
pro-rata rights, information rights, board seats, vesting, conditions before
closing and the deadline. A short deadline is pressure: the user can ask for
time to take advice. Give the list of questions to take to a qualified
startup lawyer in their country. Never say a clause is fine or tell the user
to sign.

## 5. Build the data room

```bash
python3 ../biz/bin/biz.py dataroom init
```

Nine folders in `~/.claude/business/dataroom`, from company to customers.
Fill them from the crew where you can: the deck printed to PDF, the plan,
`plan/market-size.md`, the model CSV. Legal papers, accounts, bank
statements and the cap table come from the user; never draft a document to
fill a gap. Put the month in each file name (`model-2026-12.csv`) so the age
check works.

## 6. Check it

```bash
python3 ../biz/bin/biz.py dataroom check --stale-days 90
```

Read back what is missing, what is out of date, and the REMOVE NOW list:
passwords, keys and tokens, ID documents, raw customer lists or email
exports. Remove those now; share customer counts, never names and emails.
The checker matches file names only, so look at each match yourself.

**Share early** (after a good first call): company overview, deck, market,
product, team. **After a signed term sheet**: detailed financials, legal
papers, the cap table, customer contracts. `check` writes `INDEX.md`; after
the last run, add a one-line description beside each file (a new run
rewrites it). Nothing is uploaded: the user picks the sharing tool and
gives each investor their own view-only link.

## 7. Keep the board honest

```bash
python3 ../biz/bin/biz.py board move harbour diligence --board investors --next-step "data room link sent"
python3 ../biz/bin/biz.py board move harbour term-sheet --board investors --note "terms received; lawyer reviewing"
python3 ../biz/bin/biz.py forecast --board investors
```

Move to `committed` only when the documents are signed and the lawyer
confirms it: `board move harbour committed --board investors`.

## 8. Hand over

```
CLOSING
terms       capped agreement, 300,000 at a 3m cap: 10.00% at the cap
flags       6 questions for your lawyer (preference, ratchet, board, vesting...)
data room   9 of 25 items, 2 removed (keys, customer emails), index written
board       Harbour Seed at term-sheet
next        biz-updates to keep every investor posted while it closes
```

Ask: **"Shall I turn these flags into a question list for your lawyer?"**
Log it:
`python3 ../biz/bin/biz.py log add --skill biz-close --kind terms --summary "term sheet scanned, 6 lawyer questions, data room 9 of 25"`

## Never

- give legal, tax or investment advice, or say a term is safe to sign
- tell the user to sign anything; a qualified lawyer reviews it first
- present the maths as the official cap table
- upload, share or email the data room, or draft a legal document to fill it
- leave passwords, keys, ID documents or raw customer data in the room
