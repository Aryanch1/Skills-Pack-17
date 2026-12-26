---
name: Agent Output Acceptance Test Planner
description: "Writes acceptance tests for agent output so done means checked against criteria, not just delivered. Trigger with /agent-output-acceptance-test-planner, or in plain words such as use Agent Output Acceptance Test Planner for this. Help trigger: /agent-output-acceptance-test-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Output Acceptance Test Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Daily Work

Writes acceptance tests for agent output so done means checked against criteria, not just delivered.

## How to trigger this skill

**Command style**

- `/agent-output-acceptance-test-planner`
- `/agent-output-acceptance-test-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Output Acceptance Test Planner for this"
- "Writes acceptance tests for agent output so done means checked against criteria, not just delivered."
- "Run /agent-output-acceptance-test-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-output-acceptance-test-planner help`
- "What does /agent-output-acceptance-test-planner do?"
- "What does this skill do?"
- "Explain the Agent Output Acceptance Test Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent task type
2. quality criteria
3. examples of good and bad output

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Turn each criterion into a pass or fail check.
2. Add one check for invented facts or numbers.
3. Define what happens on fail: retry, escalate, or discard.
4. Keep the test under two minutes to run.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT OUTPUT ACCEPTANCE TEST PLANNER RESULT
Acceptance checks: <...>
Fact check: <...>
Fail path: <...>
Time budget: <...>
```

## Honesty rules

- Never accept output on confidence alone; every claim needs a check or a source.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Task: research summaries. Criteria: sources cited, under 300 words, no invented stats.

Output:

```
AGENT OUTPUT ACCEPTANCE TEST PLANNER RESULT
Acceptance checks: Checks: citations present, length, structure.
Fact check: Every statistic must trace to a cited source.
Fail path: Fail once retries with feedback, twice escalates to human.
Time budget: Test runs in about ninety seconds per summary.
```
