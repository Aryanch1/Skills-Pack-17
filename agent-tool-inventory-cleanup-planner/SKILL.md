---
name: Agent Tool Inventory Cleanup Planner
description: "Cleans up an agent tool inventory: unused tools removed, overlapping tools merged, risky tools fenced. Trigger with /agent-tool-inventory-cleanup-planner, or in plain words such as use Agent Tool Inventory Cleanup Planner for this. Help trigger: /agent-tool-inventory-cleanup-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Tool Inventory Cleanup Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Daily Work

Cleans up an agent tool inventory: unused tools removed, overlapping tools merged, risky tools fenced.

## How to trigger this skill

**Command style**

- `/agent-tool-inventory-cleanup-planner`
- `/agent-tool-inventory-cleanup-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Tool Inventory Cleanup Planner for this"
- "Cleans up an agent tool inventory: unused tools removed, overlapping tools merged, risky tools fenced."
- "Run /agent-tool-inventory-cleanup-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-tool-inventory-cleanup-planner help`
- "What does /agent-tool-inventory-cleanup-planner do?"
- "What does this skill do?"
- "Explain the Agent Tool Inventory Cleanup Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. list of tools agents can call
2. usage in last 30 days
3. risk level per tool

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Mark tools unused in 30 days for removal.
2. Find overlaps where two tools do one job.
3. Fence high risk tools behind approval.
4. Write the final inventory with owner and purpose per tool.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT TOOL INVENTORY CLEANUP PLANNER RESULT
Removal list: <...>
Overlaps: <...>
Fenced tools: <...>
Final inventory: <...>
```

## Honesty rules

- Never remove a tool a scheduled job depends on without checking first.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tools: 14 total, 4 unused, 2 overlapping search tools, 1 payment tool.

Output:

```
AGENT TOOL INVENTORY CLEANUP PLANNER RESULT
Removal list: Four unused tools listed for removal after dependency check.
Overlaps: Two search tools overlap; keep the cited one.
Fenced tools: Payment tool fenced behind human approval.
Final inventory: Final inventory: 9 tools, each with purpose and owner.
```
