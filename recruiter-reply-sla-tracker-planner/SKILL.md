---
name: Recruiter Reply Sla Tracker Planner
description: "Tracks recruiter conversations against a reply service level so warm threads never go cold during January hiring. Trigger with /recruiter-reply-sla-tracker-planner, or in plain words such as use Recruiter Reply Sla Tracker Planner for this. Help trigger: /recruiter-reply-sla-tracker-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Recruiter Reply Sla Tracker Planner

Author: Aryanmouli Cherupalli

Theme: January Job Hunt and Career Moves

Tracks recruiter conversations against a reply service level so warm threads never go cold during January hiring.

## How to trigger this skill

**Command style**

- `/recruiter-reply-sla-tracker-planner`
- `/recruiter-reply-sla-tracker-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Recruiter Reply Sla Tracker Planner for this"
- "Tracks recruiter conversations against a reply service level so warm threads never go cold during January hiring."
- "Run /recruiter-reply-sla-tracker-planner on my details"

**Help style** - hear what this skill does without running it:

- `/recruiter-reply-sla-tracker-planner help`
- "What does /recruiter-reply-sla-tracker-planner do?"
- "What does this skill do?"
- "Explain the Recruiter Reply Sla Tracker Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. active recruiter threads
2. last message date and who owes reply
3. target response times

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List threads by days waiting and who owes the next reply.
2. Flag threads past the response target.
3. Draft the shortest useful reply for each overdue thread.
4. Set a daily ten minute sweep time.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RECRUITER REPLY SLA TRACKER PLANNER RESULT
Thread list: <...>
Overdue flags: <...>
Reply drafts: <...>
Daily sweep: <...>
```

## Honesty rules

- Never send replies yourself; drafts wait for owner approval.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Threads: 5 active, 2 waiting on me for 3 days, target reply within 1 day.

Output:

```
RECRUITER REPLY SLA TRACKER PLANNER RESULT
Thread list: Five threads sorted by wait time.
Overdue flags: Two threads overdue at 3 days against 1 day target.
Reply drafts: Two short drafts ready for approval.
Daily sweep: Daily sweep set for 9 am, ten minutes.
```
