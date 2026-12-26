---
name: Behavioral Story Gap Filler Planner
description: "Finds missing behavioral interview story types and builds them from real experience before January interviews. Trigger with /behavioral-story-gap-filler-planner, or in plain words such as use Behavioral Story Gap Filler Planner for this. Help trigger: /behavioral-story-gap-filler-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Behavioral Story Gap Filler Planner

Author: Aryanmouli Cherupalli

Theme: January Job Hunt and Career Moves

Finds missing behavioral interview story types and builds them from real experience before January interviews.

## How to trigger this skill

**Command style**

- `/behavioral-story-gap-filler-planner`
- `/behavioral-story-gap-filler-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Behavioral Story Gap Filler Planner for this"
- "Finds missing behavioral interview story types and builds them from real experience before January interviews."
- "Run /behavioral-story-gap-filler-planner on my details"

**Help style** - hear what this skill does without running it:

- `/behavioral-story-gap-filler-planner help`
- "What does /behavioral-story-gap-filler-planner do?"
- "What does this skill do?"
- "Explain the Behavioral Story Gap Filler Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. stories already prepared
2. target role competencies
3. recent work examples

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map prepared stories to competency types.
2. Name the gaps with no story.
3. Build each gap story from a real example in STAR form.
4. Mark any story that still needs a real example.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
BEHAVIORAL STORY GAP FILLER PLANNER RESULT
Story map: <...>
Gaps: <...>
New stories: <...>
Missing examples: <...>
```

## Honesty rules

- Never fabricate experience; a gap with no real example stays marked open.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Prepared: teamwork and deadline stories. Gaps: conflict and failure. Example: disagreed on API design, shipped compromise.

Output:

```
BEHAVIORAL STORY GAP FILLER PLANNER RESULT
Story map: Two competencies covered, two gaps found.
Gaps: Conflict and failure have no story yet.
New stories: Conflict story built from API design disagreement.
Missing examples: Failure story still needs a real example, marked open.
```
