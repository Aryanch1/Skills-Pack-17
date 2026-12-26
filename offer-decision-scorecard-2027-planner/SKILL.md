---
name: Offer Decision Scorecard 2027 Planner
description: "Scores job offers on a weighted scorecard set before emotions run high, so the 2027 decision is defensible. Trigger with /offer-decision-scorecard-2027-planner, or in plain words such as use Offer Decision Scorecard 2027 Planner for this. Help trigger: /offer-decision-scorecard-2027-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Offer Decision Scorecard 2027 Planner

Author: Aryanmouli Cherupalli

Theme: January Job Hunt and Career Moves

Scores job offers on a weighted scorecard set before emotions run high, so the 2027 decision is defensible.

## How to trigger this skill

**Command style**

- `/offer-decision-scorecard-2027-planner`
- `/offer-decision-scorecard-2027-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Offer Decision Scorecard 2027 Planner for this"
- "Scores job offers on a weighted scorecard set before emotions run high, so the 2027 decision is defensible."
- "Run /offer-decision-scorecard-2027-planner on my details"

**Help style** - hear what this skill does without running it:

- `/offer-decision-scorecard-2027-planner help`
- "What does /offer-decision-scorecard-2027-planner do?"
- "What does this skill do?"
- "Explain the Offer Decision Scorecard 2027 Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. offers received
2. decision criteria and weights
3. deadlines

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Fix weights before scoring any offer.
2. Score each offer per criterion with evidence notes.
3. Flag deal breakers separately from total score.
4. Write the decision and the reason in one paragraph.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
OFFER DECISION SCORECARD 2027 PLANNER RESULT
Weights: <...>
Scores: <...>
Deal breakers: <...>
Decision note: <...>
```

## Honesty rules

- Never change weights after seeing totals to force a favorite; note any change.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Criteria: pay 30, growth 30, remote 20, team 20. Two offers scored.

Output:

```
OFFER DECISION SCORECARD 2027 PLANNER RESULT
Weights: Weights fixed before scoring.
Scores: Offer B leads 82 to 76 on growth and remote.
Deal breakers: No deal breakers on either offer.
Decision note: Decision note records B chosen for growth despite lower pay.
```
