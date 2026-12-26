---
name: Human Agent Shift Swap Planner
description: "Plans shift swaps between human and agent across the day so each handles the hours and tasks they do best. Trigger with /human-agent-shift-swap-planner, or in plain words such as use Human Agent Shift Swap Planner for this. Help trigger: /human-agent-shift-swap-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Human Agent Shift Swap Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Daily Work

Plans shift swaps between human and agent across the day so each handles the hours and tasks they do best.

## How to trigger this skill

**Command style**

- `/human-agent-shift-swap-planner`
- `/human-agent-shift-swap-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Human Agent Shift Swap Planner for this"
- "Plans shift swaps between human and agent across the day so each handles the hours and tasks they do best."
- "Run /human-agent-shift-swap-planner on my details"

**Help style** - hear what this skill does without running it:

- `/human-agent-shift-swap-planner help`
- "What does /human-agent-shift-swap-planner do?"
- "What does this skill do?"
- "Explain the Human Agent Shift Swap Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. daily task list
2. human peak hours
3. agent capabilities and limits

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Assign tasks by judgment need, not convenience.
2. Give agents overnight and batch work, human decision windows.
3. Write handover notes at each swap point.
4. Define what agents must never start without human awake approval.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HUMAN AGENT SHIFT SWAP PLANNER RESULT
Assignments: <...>
Swap times: <...>
Handover format: <...>
Never start list: <...>
```

## Honesty rules

- Never assign irreversible actions to unsupervised agent hours.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tasks: research, drafting, approvals, publishing. Human peak 9 to 12.

Output:

```
HUMAN AGENT SHIFT SWAP PLANNER RESULT
Assignments: Agents research and draft overnight; human approves 9 to 12.
Swap times: Swaps at 9 am handover and 12 pm queue return.
Handover format: Handover: done, blocked, decisions needed.
Never start list: Publishing and payments never start unsupervised.
```
