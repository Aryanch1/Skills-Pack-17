---
name: Agent Weekend Queue Planner
description: "Builds a weekend agent queue of safe background work so Monday starts with drafts ready, not risks taken. Trigger with /agent-weekend-queue-planner, or in plain words such as use Agent Weekend Queue Planner for this. Help trigger: /agent-weekend-queue-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Weekend Queue Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Daily Work

Builds a weekend agent queue of safe background work so Monday starts with drafts ready, not risks taken.

## How to trigger this skill

**Command style**

- `/agent-weekend-queue-planner`
- `/agent-weekend-queue-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Weekend Queue Planner for this"
- "Builds a weekend agent queue of safe background work so Monday starts with drafts ready, not risks taken."
- "Run /agent-weekend-queue-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-weekend-queue-planner help`
- "What does /agent-weekend-queue-planner do?"
- "What does this skill do?"
- "Explain the Agent Weekend Queue Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. backlog tasks
2. tasks safe without supervision
3. Monday priorities

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Filter backlog to reversible, no-send tasks only.
2. Order queue by Monday value.
3. Set stop conditions: cost cap and error limit.
4. Write Monday review checklist for queue output.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT WEEKEND QUEUE PLANNER RESULT
Weekend queue: <...>
Excluded tasks: <...>
Stop conditions: <...>
Monday review: <...>
```

## Honesty rules

- Never queue sending, publishing, or spending for unsupervised hours.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Backlog: research, drafts, data cleanup, email sends, report generation.

Output:

```
AGENT WEEKEND QUEUE PLANNER RESULT
Weekend queue: Queue: research, drafts, cleanup, report generation.
Excluded tasks: Email sends excluded until human review.
Stop conditions: Stop at cost cap or three errors, whichever first.
Monday review: Monday checklist reviews each output before use.
```
