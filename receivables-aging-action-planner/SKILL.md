---
name: Receivables Aging Action Planner
description: "Sorts unpaid invoices by age and assigns the next action per bucket so old receivables stop aging quietly. Trigger with /receivables-aging-action-planner, or in plain words such as use Receivables Aging Action Planner for this. Help trigger: /receivables-aging-action-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Receivables Aging Action Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Money and Operations Reset

Sorts unpaid invoices by age and assigns the next action per bucket so old receivables stop aging quietly.

## How to trigger this skill

**Command style**

- `/receivables-aging-action-planner`
- `/receivables-aging-action-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Receivables Aging Action Planner for this"
- "Sorts unpaid invoices by age and assigns the next action per bucket so old receivables stop aging quietly."
- "Run /receivables-aging-action-planner on my details"

**Help style** - hear what this skill does without running it:

- `/receivables-aging-action-planner help`
- "What does /receivables-aging-action-planner do?"
- "What does this skill do?"
- "Explain the Receivables Aging Action Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. unpaid invoice list with dates
2. amounts and customers
3. payment terms

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Bucket invoices: current, 1 to 30, 31 to 60, over 60 days late.
2. Total each bucket.
3. Assign action per bucket: reminder, call, hold work, escalate.
4. Set a weekly review until over 60 bucket empties.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RECEIVABLES AGING ACTION PLANNER RESULT
Aging buckets: <...>
Bucket totals: <...>
Actions: <...>
Review cadence: <...>
```

## Honesty rules

- Never threaten action you will not take; each step must be real.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Invoices: 9 unpaid, 2 over 60 days totaling 3400, 3 in 31 to 60.

Output:

```
RECEIVABLES AGING ACTION PLANNER RESULT
Aging buckets: Buckets filled: 4 current, 3 at 31 to 60, 2 over 60.
Bucket totals: Over 60 bucket totals 3400.
Actions: Over 60 gets call plus work hold; 31 to 60 gets reminder plus call.
Review cadence: Weekly review Fridays until over 60 clears.
```
