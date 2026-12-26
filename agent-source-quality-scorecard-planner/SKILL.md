---
name: Agent Source Quality Scorecard Planner
description: "Scores the sources agents rely on so research rests on proven sources, not whatever ranked first. Trigger with /agent-source-quality-scorecard-planner, or in plain words such as use Agent Source Quality Scorecard Planner for this. Help trigger: /agent-source-quality-scorecard-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Source Quality Scorecard Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Daily Work

Scores the sources agents rely on so research rests on proven sources, not whatever ranked first.

## How to trigger this skill

**Command style**

- `/agent-source-quality-scorecard-planner`
- `/agent-source-quality-scorecard-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Source Quality Scorecard Planner for this"
- "Scores the sources agents rely on so research rests on proven sources, not whatever ranked first."
- "Run /agent-source-quality-scorecard-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-source-quality-scorecard-planner help`
- "What does /agent-source-quality-scorecard-planner do?"
- "What does this skill do?"
- "Explain the Agent Source Quality Scorecard Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. source list agents use
2. past accuracy notes
3. topic areas

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score each source on accuracy, freshness, and bias.
2. Mark sources that failed before and why.
3. Set a minimum score for unattended research.
4. Schedule quarterly rescoring.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT SOURCE QUALITY SCORECARD PLANNER RESULT
Source scores: <...>
Failure notes: <...>
Minimum bar: <...>
Rescore date: <...>
```

## Honesty rules

- Never treat a single source as truth for high stakes claims; require two.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sources: official docs, two blogs, forum threads, vendor marketing pages.

Output:

```
AGENT SOURCE QUALITY SCORECARD PLANNER RESULT
Source scores: Official docs highest, marketing pages lowest.
Failure notes: One blog failed twice on dates, marked.
Minimum bar: Unattended research needs score 7 plus and two sources.
Rescore date: Rescoring set quarterly, next in March.
```
