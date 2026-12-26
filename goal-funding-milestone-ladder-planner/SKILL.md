---
name: Goal Funding Milestone Ladder Planner
description: "Breaks a 2027 savings goal into monthly milestones with catch up rules for missed months. Trigger with /goal-funding-milestone-ladder-planner, or in plain words such as use Goal Funding Milestone Ladder Planner for this. Help trigger: /goal-funding-milestone-ladder-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Goal Funding Milestone Ladder Planner

Author: Aryanmouli Cherupalli

Theme: Year-End Wrap-Up and 2027 Planning

Breaks a 2027 savings goal into monthly milestones with catch up rules for missed months.

## How to trigger this skill

**Command style**

- `/goal-funding-milestone-ladder-planner`
- `/goal-funding-milestone-ladder-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Goal Funding Milestone Ladder Planner for this"
- "Breaks a 2027 savings goal into monthly milestones with catch up rules for missed months."
- "Run /goal-funding-milestone-ladder-planner on my details"

**Help style** - hear what this skill does without running it:

- `/goal-funding-milestone-ladder-planner help`
- "What does /goal-funding-milestone-ladder-planner do?"
- "What does this skill do?"
- "Explain the Goal Funding Milestone Ladder Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. goal amount and deadline
2. current savings
3. monthly amount possible

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Divide the remaining amount across the months left.
2. Build milestone checkpoints every quarter.
3. Write the catch up rule for a missed month in advance.
4. Name what gets cut first if income drops.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
GOAL FUNDING MILESTONE LADDER PLANNER RESULT
Monthly amount: <...>
Milestones: <...>
Catch up rule: <...>
Cut order: <...>
```

## Honesty rules

- Never give financial advice beyond arithmetic on user numbers; show the math.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Goal 6000 by December 2027, saved 1200, can save 400 monthly.

Output:

```
GOAL FUNDING MILESTONE LADDER PLANNER RESULT
Monthly amount: Remaining 4800 over 12 months equals 400 monthly, exactly on plan.
Milestones: Checkpoints: 2400 by March, 3600 by June, 4800 by September, 6000 by December.
Catch up rule: Missed month spreads across remaining months, capped at 50 extra.
Cut order: Cut dining out first, then subscriptions.
```
