---
name: Agent Interruption Budget Planner
description: "Sets an interruption budget for agents: what may interrupt the human now, what batches, and what never interrupts. Trigger with /agent-interruption-budget-planner, or in plain words such as use Agent Interruption Budget Planner for this. Help trigger: /agent-interruption-budget-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Interruption Budget Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Daily Work

Sets an interruption budget for agents: what may interrupt the human now, what batches, and what never interrupts.

## How to trigger this skill

**Command style**

- `/agent-interruption-budget-planner`
- `/agent-interruption-budget-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Interruption Budget Planner for this"
- "Sets an interruption budget for agents: what may interrupt the human now, what batches, and what never interrupts."
- "Run /agent-interruption-budget-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-interruption-budget-planner help`
- "What does /agent-interruption-budget-planner do?"
- "What does this skill do?"
- "Explain the Agent Interruption Budget Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent tasks running
2. events that currently interrupt
3. focus hours to protect

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Classify events into interrupt now, batch, and silent log.
2. Set a daily interruption cap with overflow to batch.
3. Write the exact wording of an allowed interruption.
4. Review the log weekly and demote noisy categories.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT INTERRUPTION BUDGET PLANNER RESULT
Event classes: <...>
Daily cap: <...>
Interruption format: <...>
Review rule: <...>
```

## Honesty rules

- Never let an agent interrupt for routine progress; only decisions and risks qualify.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Events: build failures, finished drafts, approval requests, cost alerts. Focus 9 to 12.

Output:

```
AGENT INTERRUPTION BUDGET PLANNER RESULT
Event classes: Failures and approvals interrupt; drafts batch; progress silent.
Daily cap: Cap 5 interruptions daily, overflow batches to 4 pm.
Interruption format: Format: decision needed, options, recommendation, deadline.
Review rule: Weekly review demotes any category that never changed a decision.
```
