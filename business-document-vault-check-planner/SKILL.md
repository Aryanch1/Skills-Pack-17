---
name: Business Document Vault Check Planner
description: "Checks the business document vault: licenses, insurance, contracts, and access, all current and findable before 2027. Trigger with /business-document-vault-check-planner, or in plain words such as use Business Document Vault Check Planner for this. Help trigger: /business-document-vault-check-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Business Document Vault Check Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Money and Operations Reset

Checks the business document vault: licenses, insurance, contracts, and access, all current and findable before 2027.

## How to trigger this skill

**Command style**

- `/business-document-vault-check-planner`
- `/business-document-vault-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Business Document Vault Check Planner for this"
- "Checks the business document vault: licenses, insurance, contracts, and access, all current and findable before 2027."
- "Run /business-document-vault-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/business-document-vault-check-planner help`
- "What does /business-document-vault-check-planner do?"
- "What does this skill do?"
- "Explain the Business Document Vault Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. document list
2. expiry dates
3. who can access what

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List critical documents with expiry dates.
2. Flag anything expiring in the next 90 days.
3. Verify two people can find each critical document.
4. Record renewal owner and reminder date per document.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
BUSINESS DOCUMENT VAULT CHECK PLANNER RESULT
Vault index: <...>
Expiry flags: <...>
Access check: <...>
Renewal owners: <...>
```

## Honesty rules

- Never store passwords in the vault index; record location of credentials, not values.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Documents: business license expires March, insurance renewed, lease copy missing.

Output:

```
BUSINESS DOCUMENT VAULT CHECK PLANNER RESULT
Vault index: Index built for license, insurance, lease, contracts.
Expiry flags: License flagged, expires within 90 days.
Access check: Lease copy missing, retrieval assigned.
Renewal owners: Renewal owner and reminder set per document.
```
