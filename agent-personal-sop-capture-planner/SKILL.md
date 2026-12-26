---
name: Agent Personal Sop Capture Planner
description: "Captures a repeated personal workflow into a standard operating procedure an agent can run the same way every time. Trigger with /agent-personal-sop-capture-planner, or in plain words such as use Agent Personal Sop Capture Planner for this. Help trigger: /agent-personal-sop-capture-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Personal Sop Capture Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Daily Work

Captures a repeated personal workflow into a standard operating procedure an agent can run the same way every time.

## How to trigger this skill

**Command style**

- `/agent-personal-sop-capture-planner`
- `/agent-personal-sop-capture-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Personal Sop Capture Planner for this"
- "Captures a repeated personal workflow into a standard operating procedure an agent can run the same way every time."
- "Run /agent-personal-sop-capture-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-personal-sop-capture-planner help`
- "What does /agent-personal-sop-capture-planner do?"
- "What does this skill do?"
- "Explain the Agent Personal Sop Capture Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. workflow done repeatedly
2. steps as actually performed
3. quality bar

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Record steps in order with inputs and outputs.
2. Mark judgment points that stay human.
3. Add failure handling for the two likeliest breaks.
4. Test the SOP once end to end before trusting it.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT PERSONAL SOP CAPTURE PLANNER RESULT
SOP steps: <...>
Human judgment points: <...>
Failure handling: <...>
Test result: <...>
```

## Honesty rules

- Never write the idealized workflow; capture the real one, warts included.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Workflow: weekly report, 6 steps, judgment on highlights, breaks when data late.

Output:

```
AGENT PERSONAL SOP CAPTURE PLANNER RESULT
SOP steps: Six steps documented with inputs and outputs.
Human judgment points: Highlight selection stays human.
Failure handling: Late data path: draft with gaps flagged, never invent.
Test result: Test run completed, one step clarified.
```
