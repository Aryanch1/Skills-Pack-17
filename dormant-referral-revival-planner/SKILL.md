---
name: Dormant Referral Revival Planner
description: "Revives dormant referral contacts with a short update message that gives them something new to refer. Trigger with /dormant-referral-revival-planner, or in plain words such as use Dormant Referral Revival Planner for this. Help trigger: /dormant-referral-revival-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Dormant Referral Revival Planner

Author: Aryanmouli Cherupalli

Theme: January Job Hunt and Career Moves

Revives dormant referral contacts with a short update message that gives them something new to refer.

## How to trigger this skill

**Command style**

- `/dormant-referral-revival-planner`
- `/dormant-referral-revival-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Dormant Referral Revival Planner for this"
- "Revives dormant referral contacts with a short update message that gives them something new to refer."
- "Run /dormant-referral-revival-planner on my details"

**Help style** - hear what this skill does without running it:

- `/dormant-referral-revival-planner help`
- "What does /dormant-referral-revival-planner do?"
- "What does this skill do?"
- "Explain the Dormant Referral Revival Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. dormant contacts and last contact date
2. what changed since last contact
3. target roles

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort contacts by relationship warmth and recency.
2. Write an update first message, ask second, never ask cold.
3. Give each contact one specific role type to watch for.
4. Set a follow up date if no reply in ten days.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DORMANT REFERRAL REVIVAL PLANNER RESULT
Contact order: <...>
Message drafts: <...>
Role ask per contact: <...>
Follow up dates: <...>
```

## Honesty rules

- Never invent a relationship or past conversation that did not happen.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Contacts: ex manager silent 8 months, alumni contact 1 year, recruiter 6 months. New: shipped two apps.

Output:

```
DORMANT REFERRAL REVIVAL PLANNER RESULT
Contact order: Ex manager first, then recruiter, then alumni.
Message drafts: Drafts lead with two shipped apps, then one clear ask.
Role ask per contact: Backend roles for manager, full stack for recruiter.
Follow up dates: Follow ups set ten days after each send.
```
