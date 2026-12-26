---
name: January Hiring Wave Target List Planner
description: "Builds a January hiring wave target list: companies likely hiring after budgets reset, ranked by fit and timing. Trigger with /january-hiring-wave-target-list-planner, or in plain words such as use January Hiring Wave Target List Planner for this. Help trigger: /january-hiring-wave-target-list-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# January Hiring Wave Target List Planner

Author: Aryanmouli Cherupalli

Theme: January Job Hunt and Career Moves

Builds a January hiring wave target list: companies likely hiring after budgets reset, ranked by fit and timing.

## How to trigger this skill

**Command style**

- `/january-hiring-wave-target-list-planner`
- `/january-hiring-wave-target-list-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use January Hiring Wave Target List Planner for this"
- "Builds a January hiring wave target list: companies likely hiring after budgets reset, ranked by fit and timing."
- "Run /january-hiring-wave-target-list-planner on my details"

**Help style** - hear what this skill does without running it:

- `/january-hiring-wave-target-list-planner help`
- "What does /january-hiring-wave-target-list-planner do?"
- "What does this skill do?"
- "Explain the January Hiring Wave Target List Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. target roles
2. companies of interest
3. must have criteria

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score each company on role fit and January timing signals.
2. Separate apply now from watch list.
3. Cap the active list at a number applications can cover well.
4. Write the first action and date for the top five.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
JANUARY HIRING WAVE TARGET LIST PLANNER RESULT
Ranked targets: <...>
Apply now list: <...>
Watch list: <...>
First actions: <...>
```

## Honesty rules

- Never claim a company is hiring without a posting or signal the user provided.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Targets: 8 companies, 3 posted roles this week, capacity 10 strong applications weekly.

Output:

```
JANUARY HIRING WAVE TARGET LIST PLANNER RESULT
Ranked targets: Eight companies ranked by fit and fresh postings.
Apply now list: Three with live postings go to apply now.
Watch list: Five without postings go to watch list with weekly check.
First actions: Top five actions dated across Jan 5 to 9.
```
