---
name: Quarterly Tax Estimate Prep Planner
description: "Prepares quarterly tax estimate inputs: income, expenses, and payments already made, organized for the accountant. Trigger with /quarterly-tax-estimate-prep-planner, or in plain words such as use Quarterly Tax Estimate Prep Planner for this. Help trigger: /quarterly-tax-estimate-prep-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Quarterly Tax Estimate Prep Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Money and Operations Reset

Prepares quarterly tax estimate inputs: income, expenses, and payments already made, organized for the accountant.

## How to trigger this skill

**Command style**

- `/quarterly-tax-estimate-prep-planner`
- `/quarterly-tax-estimate-prep-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Quarterly Tax Estimate Prep Planner for this"
- "Prepares quarterly tax estimate inputs: income, expenses, and payments already made, organized for the accountant."
- "Run /quarterly-tax-estimate-prep-planner on my details"

**Help style** - hear what this skill does without running it:

- `/quarterly-tax-estimate-prep-planner help`
- "What does /quarterly-tax-estimate-prep-planner do?"
- "What does this skill do?"
- "Explain the Quarterly Tax Estimate Prep Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. income by quarter
2. expenses by quarter
3. estimated payments made

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Total income and expenses per quarter.
2. Subtract payments already made.
3. Flag missing records before the deadline.
4. Package a one page summary for the accountant.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
QUARTERLY TAX ESTIMATE PREP PLANNER RESULT
Quarter totals: <...>
Payments applied: <...>
Missing records: <...>
Accountant summary: <...>
```

## Honesty rules

- General preparation only, not tax advice; the accountant computes what is owed.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Income Q4 28000, expenses 17000, payments made 3000 this year.

Output:

```
QUARTERLY TAX ESTIMATE PREP PLANNER RESULT
Quarter totals: Q4 net 11000 shown with quarter breakdown.
Payments applied: Payments of 3000 applied against the year.
Missing records: Two expense receipts missing, flagged.
Accountant summary: One page summary packaged for accountant review.
```
