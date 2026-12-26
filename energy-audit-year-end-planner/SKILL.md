---
name: Energy Audit Year End Planner
description: "Audits where energy actually went this year versus where it was meant to go, and plans 2027 around real energy patterns. Trigger with /energy-audit-year-end-planner, or in plain words such as use Energy Audit Year End Planner for this. Help trigger: /energy-audit-year-end-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Energy Audit Year End Planner

Author: Aryanmouli Cherupalli

Theme: Year-End Wrap-Up and 2027 Planning

Audits where energy actually went this year versus where it was meant to go, and plans 2027 around real energy patterns.

## How to trigger this skill

**Command style**

- `/energy-audit-year-end-planner`
- `/energy-audit-year-end-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Energy Audit Year End Planner for this"
- "Audits where energy actually went this year versus where it was meant to go, and plans 2027 around real energy patterns."
- "Run /energy-audit-year-end-planner on my details"

**Help style** - hear what this skill does without running it:

- `/energy-audit-year-end-planner help`
- "What does /energy-audit-year-end-planner do?"
- "What does this skill do?"
- "Explain the Energy Audit Year End Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. typical week schedule
2. activities that drain and restore
3. best hours of the day

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map drains and restorers onto the weekly schedule.
2. Find mismatches: hard work scheduled in low energy slots.
3. Move one draining block and protect one restoring block.
4. Set a weekly energy check question for 2027.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ENERGY AUDIT YEAR END PLANNER RESULT
Energy map: <...>
Mismatches: <...>
Schedule changes: <...>
Weekly check: <...>
```

## Honesty rules

- Never give medical advice; this is schedule planning, not health diagnosis.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Deep work scheduled 9 pm when tired; walks restore; best hours 8 to 11 am; admin drains.

Output:

```
ENERGY AUDIT YEAR END PLANNER RESULT
Energy map: Restorers: morning walks. Drains: late admin and 9 pm deep work.
Mismatches: Deep work sits in the lowest energy slot.
Schedule changes: Move deep work to 8 to 11 am; admin to afternoons.
Weekly check: Friday check: did mornings stay protected?
```
