---
name: Agent Mistake Pattern Review Planner
description: "Reviews agent mistakes weekly for patterns so the same failure stops recurring instead of being fixed one by one. Trigger with /agent-mistake-pattern-review-planner, or in plain words such as use Agent Mistake Pattern Review Planner for this. Help trigger: /agent-mistake-pattern-review-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Mistake Pattern Review Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Daily Work

Reviews agent mistakes weekly for patterns so the same failure stops recurring instead of being fixed one by one.

## How to trigger this skill

**Command style**

- `/agent-mistake-pattern-review-planner`
- `/agent-mistake-pattern-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Mistake Pattern Review Planner for this"
- "Reviews agent mistakes weekly for patterns so the same failure stops recurring instead of being fixed one by one."
- "Run /agent-mistake-pattern-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-mistake-pattern-review-planner help`
- "What does /agent-mistake-pattern-review-planner do?"
- "What does this skill do?"
- "Explain the Agent Mistake Pattern Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. mistake log from the week
2. task types involved
3. current instructions

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group mistakes by pattern, not by incident.
2. Find the instruction or missing check behind each pattern.
3. Write one fix per pattern: rule, checklist, or example.
4. Verify next week whether the pattern repeated.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MISTAKE PATTERN REVIEW PLANNER RESULT
Patterns: <...>
Root causes: <...>
Fixes: <...>
Verification: <...>
```

## Honesty rules

- Never blame the model generically; name the missing instruction or check.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Mistakes: 3 invented dates, 2 wrong links, 1 missed deadline.

Output:

```
AGENT MISTAKE PATTERN REVIEW PLANNER RESULT
Patterns: Patterns: date invention x3, link errors x2, deadline x1.
Root causes: Root cause: no date source rule, no link click check.
Fixes: Fixes: cite date source, click test links, deadline field required.
Verification: Next week recounts each pattern before closing.
```
