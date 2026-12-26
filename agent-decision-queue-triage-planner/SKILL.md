---
name: Agent Decision Queue Triage Planner
description: "Triages the queue of decisions waiting on a human so agents unblock in the right order, not arrival order. Trigger with /agent-decision-queue-triage-planner, or in plain words such as use Agent Decision Queue Triage Planner for this. Help trigger: /agent-decision-queue-triage-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Decision Queue Triage Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Daily Work

Triages the queue of decisions waiting on a human so agents unblock in the right order, not arrival order.

## How to trigger this skill

**Command style**

- `/agent-decision-queue-triage-planner`
- `/agent-decision-queue-triage-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Decision Queue Triage Planner for this"
- "Triages the queue of decisions waiting on a human so agents unblock in the right order, not arrival order."
- "Run /agent-decision-queue-triage-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-decision-queue-triage-planner help`
- "What does /agent-decision-queue-triage-planner do?"
- "What does this skill do?"
- "Explain the Agent Decision Queue Triage Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. pending decisions
2. what each blocks
3. deadlines

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score decisions by blocked work and deadline.
2. Batch small decisions into one review sitting.
3. Write options and recommendation for the top three.
4. Expire decisions whose moment has passed, with a note.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT DECISION QUEUE TRIAGE PLANNER RESULT
Priority order: <...>
Batch list: <...>
Top three briefs: <...>
Expired items: <...>
```

## Honesty rules

- Never present a decision without options and a recommendation.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Decisions: 9 pending, 2 block launches, 4 small wording calls, 1 expired vendor choice.

Output:

```
AGENT DECISION QUEUE TRIAGE PLANNER RESULT
Priority order: Launch blockers first, then deadline order.
Batch list: Four wording calls batched into one sitting.
Top three briefs: Top three briefs carry options and recommendation.
Expired items: Expired vendor choice closed with note.
```
