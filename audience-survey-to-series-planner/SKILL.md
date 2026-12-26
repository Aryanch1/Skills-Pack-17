---
name: Audience Survey To Series Planner
description: "Turns audience survey answers into a content series plan ordered by real demand, not guesses. Trigger with /audience-survey-to-series-planner, or in plain words such as use Audience Survey To Series Planner for this. Help trigger: /audience-survey-to-series-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Audience Survey To Series Planner

Author: Aryanmouli Cherupalli

Theme: Creator Economy 2027

Turns audience survey answers into a content series plan ordered by real demand, not guesses.

## How to trigger this skill

**Command style**

- `/audience-survey-to-series-planner`
- `/audience-survey-to-series-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Audience Survey To Series Planner for this"
- "Turns audience survey answers into a content series plan ordered by real demand, not guesses."
- "Run /audience-survey-to-series-planner on my details"

**Help style** - hear what this skill does without running it:

- `/audience-survey-to-series-planner help`
- "What does /audience-survey-to-series-planner do?"
- "What does this skill do?"
- "Explain the Audience Survey To Series Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. survey responses
2. recurring requests
3. production capacity

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Cluster responses into themes with counts.
2. Rank themes by demand and production cost.
3. Turn top theme into a four part series outline.
4. Reply to respondents with what got chosen and why.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AUDIENCE SURVEY TO SERIES PLANNER RESULT
Theme clusters: <...>
Ranking: <...>
Series outline: <...>
Respondent update: <...>
```

## Honesty rules

- Never claim survey demand you did not collect; counts come from responses.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Responses: 120. Requests: beginner series 45, tools 30, career 25, other 20.

Output:

```
AUDIENCE SURVEY TO SERIES PLANNER RESULT
Theme clusters: Four clusters with exact counts.
Ranking: Beginner series first on demand and low cost.
Series outline: Four part beginner series outlined episode by episode.
Respondent update: Update post thanks respondents and names the chosen series.
```
