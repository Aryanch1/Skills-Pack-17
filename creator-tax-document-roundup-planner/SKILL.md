---
name: Creator Tax Document Roundup Planner
description: "Rounds up creator income documents before tax season: platform payouts, sponsor invoices, and expense receipts in one index. Trigger with /creator-tax-document-roundup-planner, or in plain words such as use Creator Tax Document Roundup Planner for this. Help trigger: /creator-tax-document-roundup-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Creator Tax Document Roundup Planner

Author: Aryanmouli Cherupalli

Theme: Creator Economy 2027

Rounds up creator income documents before tax season: platform payouts, sponsor invoices, and expense receipts in one index.

## How to trigger this skill

**Command style**

- `/creator-tax-document-roundup-planner`
- `/creator-tax-document-roundup-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Creator Tax Document Roundup Planner for this"
- "Rounds up creator income documents before tax season: platform payouts, sponsor invoices, and expense receipts in one index."
- "Run /creator-tax-document-roundup-planner on my details"

**Help style** - hear what this skill does without running it:

- `/creator-tax-document-roundup-planner help`
- "What does /creator-tax-document-roundup-planner do?"
- "What does this skill do?"
- "Explain the Creator Tax Document Roundup Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. income sources
2. payout records
3. expense receipts

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List every income source and its document type.
2. Match payouts to invoices and flag gaps.
3. Index expense receipts by category.
4. Write the missing document request list.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREATOR TAX DOCUMENT ROUNDUP PLANNER RESULT
Document index: <...>
Matched payouts: <...>
Expense categories: <...>
Missing list: <...>
```

## Honesty rules

- General organization only, not tax advice; a professional files the return.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Income: ad payouts, 3 sponsors, product sales. Missing one sponsor invoice copy.

Output:

```
CREATOR TAX DOCUMENT ROUNDUP PLANNER RESULT
Document index: Four income sources indexed with document types.
Matched payouts: Ad and product payouts matched; sponsors two of three matched.
Expense categories: Expenses indexed: software, equipment, contractors.
Missing list: Request copy of missing sponsor invoice this week.
```
