---
name: Expense Category Cleanup 2027 Planner
description: "Cleans expense categories for 2027 so reports answer real questions instead of hiding spend in miscellaneous. Trigger with /expense-category-cleanup-2027-planner, or in plain words such as use Expense Category Cleanup 2027 Planner for this. Help trigger: /expense-category-cleanup-2027-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Expense Category Cleanup 2027 Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Money and Operations Reset

Cleans expense categories for 2027 so reports answer real questions instead of hiding spend in miscellaneous.

## How to trigger this skill

**Command style**

- `/expense-category-cleanup-2027-planner`
- `/expense-category-cleanup-2027-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Expense Category Cleanup 2027 Planner for this"
- "Cleans expense categories for 2027 so reports answer real questions instead of hiding spend in miscellaneous."
- "Run /expense-category-cleanup-2027-planner on my details"

**Help style** - hear what this skill does without running it:

- `/expense-category-cleanup-2027-planner help`
- "What does /expense-category-cleanup-2027-planner do?"
- "What does this skill do?"
- "Explain the Expense Category Cleanup 2027 Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current categories
2. last quarter expenses
3. reports owner wants

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Find categories that hide unlike spend together.
2. Split or merge to a set the owner will actually use.
3. Recategorize last quarter as the test.
4. Write a one line rule per category for the team.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
EXPENSE CATEGORY CLEANUP 2027 PLANNER RESULT
Problem categories: <...>
New category set: <...>
Test recategorization: <...>
Category rules: <...>
```

## Honesty rules

- Never create categories nobody will maintain; fewer, clearer beats perfect.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Categories: 25, miscellaneous holds 30 percent of spend, owner wants profit per service.

Output:

```
EXPENSE CATEGORY CLEANUP 2027 PLANNER RESULT
Problem categories: Miscellaneous flagged hiding 30 percent of spend.
New category set: New set: 12 categories mapped to services.
Test recategorization: Last quarter recategorized, miscellaneous under 3 percent.
Category rules: One line rule written per category.
```
