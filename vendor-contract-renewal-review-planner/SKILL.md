---
name: Vendor Contract Renewal Review Planner
description: "Reviews vendor contracts before 2027 renewals: usage, price changes, exit terms, and negotiation points. Trigger with /vendor-contract-renewal-review-planner, or in plain words such as use Vendor Contract Renewal Review Planner for this. Help trigger: /vendor-contract-renewal-review-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Vendor Contract Renewal Review Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Money and Operations Reset

Reviews vendor contracts before 2027 renewals: usage, price changes, exit terms, and negotiation points.

## How to trigger this skill

**Command style**

- `/vendor-contract-renewal-review-planner`
- `/vendor-contract-renewal-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Vendor Contract Renewal Review Planner for this"
- "Reviews vendor contracts before 2027 renewals: usage, price changes, exit terms, and negotiation points."
- "Run /vendor-contract-renewal-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/vendor-contract-renewal-review-planner help`
- "What does /vendor-contract-renewal-review-planner do?"
- "What does this skill do?"
- "Explain the Vendor Contract Renewal Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. vendor contracts and renewal dates
2. usage levels
3. price change notices

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List renewals in date order with notice deadlines.
2. Compare cost against actual usage.
3. Note exit and auto renewal traps per contract.
4. Write negotiation asks before the notice deadline.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VENDOR CONTRACT RENEWAL REVIEW PLANNER RESULT
Renewal calendar: <...>
Usage versus cost: <...>
Traps noted: <...>
Negotiation asks: <...>
```

## Honesty rules

- Never let an auto renewal pass unreviewed; calendar the notice date, not just renewal.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Contracts: software renews Feb, notice 30 days, usage half of seats; cleaning monthly.

Output:

```
VENDOR CONTRACT RENEWAL REVIEW PLANNER RESULT
Renewal calendar: Software renewal Feb with January notice deadline first.
Usage versus cost: Paying for 20 seats, using 10.
Traps noted: Auto renews yearly unless notice given in January.
Negotiation asks: Ask: cut to 12 seats at same per seat rate.
```
