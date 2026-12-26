---
name: Agent Prompt Library Pruning Planner
description: "Prunes a prompt library down to prompts that earn their place, merging duplicates and retiring stale ones. Trigger with /agent-prompt-library-pruning-planner, or in plain words such as use Agent Prompt Library Pruning Planner for this. Help trigger: /agent-prompt-library-pruning-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Prompt Library Pruning Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Daily Work

Prunes a prompt library down to prompts that earn their place, merging duplicates and retiring stale ones.

## How to trigger this skill

**Command style**

- `/agent-prompt-library-pruning-planner`
- `/agent-prompt-library-pruning-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Prompt Library Pruning Planner for this"
- "Prunes a prompt library down to prompts that earn their place, merging duplicates and retiring stale ones."
- "Run /agent-prompt-library-pruning-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-prompt-library-pruning-planner help`
- "What does /agent-prompt-library-pruning-planner do?"
- "What does this skill do?"
- "Explain the Agent Prompt Library Pruning Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. prompt library list
2. usage counts
3. last edited dates

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Rank prompts by usage and result quality.
2. Merge near duplicates into one stronger prompt.
3. Retire prompts unused in 90 days to an archive.
4. Add a one line purpose and example to survivors.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT PROMPT LIBRARY PRUNING PLANNER RESULT
Ranking: <...>
Merges: <...>
Retired list: <...>
Survivor notes: <...>
```

## Honesty rules

- Never delete retired prompts outright; archive so good wording is recoverable.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Library: 60 prompts, 12 used weekly, 20 unused 90 days, 6 near duplicates.

Output:

```
AGENT PROMPT LIBRARY PRUNING PLANNER RESULT
Ranking: Top 12 weekly prompts ranked first.
Merges: Six duplicates merged into three prompts.
Retired list: Twenty stale prompts archived, not deleted.
Survivor notes: Survivors each carry purpose line and example.
```
