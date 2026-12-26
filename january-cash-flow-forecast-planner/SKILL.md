---
name: January Cash Flow Forecast Planner
description: "Forecasts January cash flow week by week for a small business so slow season gaps show up before they bite. Trigger with /january-cash-flow-forecast-planner, or in plain words such as use January Cash Flow Forecast Planner for this. Help trigger: /january-cash-flow-forecast-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# January Cash Flow Forecast Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Money and Operations Reset

Forecasts January cash flow week by week for a small business so slow season gaps show up before they bite.

## How to trigger this skill

**Command style**

- `/january-cash-flow-forecast-planner`
- `/january-cash-flow-forecast-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use January Cash Flow Forecast Planner for this"
- "Forecasts January cash flow week by week for a small business so slow season gaps show up before they bite."
- "Run /january-cash-flow-forecast-planner on my details"

**Help style** - hear what this skill does without running it:

- `/january-cash-flow-forecast-planner help`
- "What does /january-cash-flow-forecast-planner do?"
- "What does this skill do?"
- "Explain the January Cash Flow Forecast Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. expected income by week
2. fixed costs and due dates
3. current cash balance

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Place income and costs on their real weeks.
2. Compute running balance per week.
3. Flag weeks where balance dips under the safety floor.
4. List levers: chase invoices, delay spend, draw reserve.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
JANUARY CASH FLOW FORECAST PLANNER RESULT
Weekly forecast: <...>
Running balances: <...>
Risk weeks: <...>
Levers: <...>
```

## Honesty rules

- Never present forecast income as guaranteed; label estimates as estimates.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Balance 8000. Income weeks: 2000, 1500, 3000, 2500. Costs: rent 2200 week 1, payroll 3000 weeks 2 and 4.

Output:

```
JANUARY CASH FLOW FORECAST PLANNER RESULT
Weekly forecast: Four weeks mapped with income and costs.
Running balances: Balances: 7800, 6300, 9300, 8800 after payroll.
Risk weeks: No week under 5000 floor; week 2 is tightest.
Levers: Lever ready: chase two invoices before week 2 payroll.
```
