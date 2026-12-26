---
name: Customer Reactivation January Planner
description: "Reactivates lapsed customers in January with a useful reason to return, segmented by why they left. Trigger with /customer-reactivation-january-planner, or in plain words such as use Customer Reactivation January Planner for this. Help trigger: /customer-reactivation-january-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Customer Reactivation January Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Money and Operations Reset

Reactivates lapsed customers in January with a useful reason to return, segmented by why they left.

## How to trigger this skill

**Command style**

- `/customer-reactivation-january-planner`
- `/customer-reactivation-january-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Customer Reactivation January Planner for this"
- "Reactivates lapsed customers in January with a useful reason to return, segmented by why they left."
- "Run /customer-reactivation-january-planner on my details"

**Help style** - hear what this skill does without running it:

- `/customer-reactivation-january-planner help`
- "What does /customer-reactivation-january-planner do?"
- "What does this skill do?"
- "Explain the Customer Reactivation January Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. lapsed customer list
2. last purchase dates
3. reasons if known

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Segment by lapse length and last service.
2. Write one message per segment with a specific reason.
3. Cap contacts at two touches with an easy opt out.
4. Track replies and bookings per segment.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CUSTOMER REACTIVATION JANUARY PLANNER RESULT
Segments: <...>
Messages: <...>
Touch cap: <...>
Tracking: <...>
```

## Honesty rules

- Never spam lapsed customers; two touches maximum and opt out honored.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Lapsed: 140 customers, 60 over a year, 80 within six months.

Output:

```
CUSTOMER REACTIVATION JANUARY PLANNER RESULT
Segments: Two segments by lapse length.
Messages: Recent segment gets new year service reminder; older gets win back offer owner approved.
Touch cap: Two touches maximum, opt out in every message.
Tracking: Replies and bookings tracked per segment.
```
