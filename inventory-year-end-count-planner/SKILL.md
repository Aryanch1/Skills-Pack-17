---
name: Inventory Year End Count Planner
description: "Runs a year end inventory count that reconciles shelf, system, and shrinkage before 2027 ordering. Trigger with /inventory-year-end-count-planner, or in plain words such as use Inventory Year End Count Planner for this. Help trigger: /inventory-year-end-count-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Inventory Year End Count Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Money and Operations Reset

Runs a year end inventory count that reconciles shelf, system, and shrinkage before 2027 ordering.

## How to trigger this skill

**Command style**

- `/inventory-year-end-count-planner`
- `/inventory-year-end-count-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Inventory Year End Count Planner for this"
- "Runs a year end inventory count that reconciles shelf, system, and shrinkage before 2027 ordering."
- "Run /inventory-year-end-count-planner on my details"

**Help style** - hear what this skill does without running it:

- `/inventory-year-end-count-planner help`
- "What does /inventory-year-end-count-planner do?"
- "What does this skill do?"
- "Explain the Inventory Year End Count Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. product list
2. system quantities
3. count team and time

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Freeze movements during the count window.
2. Count by zone with two person verification on high value items.
3. Reconcile differences and investigate shrinkage patterns.
4. Set reorder points from corrected quantities.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
INVENTORY YEAR END COUNT PLANNER RESULT
Count plan: <...>
Verification: <...>
Reconciliation: <...>
Reorder points: <...>
```

## Honesty rules

- Never adjust system quantities without a counted reason recorded.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Products: 300 SKUs, 2 counters, high value items 40.

Output:

```
INVENTORY YEAR END COUNT PLANNER RESULT
Count plan: Zones assigned, movements frozen Sunday morning.
Verification: High value 40 SKUs double counted.
Reconciliation: Differences logged with reason before adjustment.
Reorder points: Reorder points reset from corrected counts.
```
