---
name: Recurring Bill 2027 Calendar Planner
description: "Maps every recurring bill and renewal onto a 2027 calendar so no annual charge lands as a surprise. Trigger with /recurring-bill-2027-calendar-planner, or in plain words such as use Recurring Bill 2027 Calendar Planner for this. Help trigger: /recurring-bill-2027-calendar-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Recurring Bill 2027 Calendar Planner

Author: Aryanmouli Cherupalli

Theme: Year-End Wrap-Up and 2027 Planning

Maps every recurring bill and renewal onto a 2027 calendar so no annual charge lands as a surprise.

## How to trigger this skill

**Command style**

- `/recurring-bill-2027-calendar-planner`
- `/recurring-bill-2027-calendar-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Recurring Bill 2027 Calendar Planner for this"
- "Maps every recurring bill and renewal onto a 2027 calendar so no annual charge lands as a surprise."
- "Run /recurring-bill-2027-calendar-planner on my details"

**Help style** - hear what this skill does without running it:

- `/recurring-bill-2027-calendar-planner help`
- "What does /recurring-bill-2027-calendar-planner do?"
- "What does this skill do?"
- "Explain the Recurring Bill 2027 Calendar Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. list of recurring bills and subscriptions
2. amount and renewal date for each
3. which ones are essential

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Place each charge on its 2027 renewal month.
2. Total the heavy months where renewals cluster.
3. Flag bills unused in the last 90 days for owner decision.
4. Set a reminder date 14 days before each annual renewal.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RECURRING BILL 2027 CALENDAR PLANNER RESULT
2027 bill calendar: <...>
Heavy months: <...>
Unused flags: <...>
Reminder dates: <...>
```

## Honesty rules

- Never cancel anything yourself; flag for the owner and never invent amounts.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Bills: hosting 120 yearly in March, music 11 monthly, design tool 240 yearly in March, unused gym app 15 monthly.

Output:

```
RECURRING BILL 2027 CALENDAR PLANNER RESULT
2027 bill calendar: Monthly music and gym app; March hosting and design tool.
Heavy months: March totals 360 in annual renewals plus monthly bills.
Unused flags: Gym app unused 90 days, flagged for owner decision.
Reminder dates: Reminders set 14 days before March renewals.
```
