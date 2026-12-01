---
name: jira-ticket-analyze
description: Reads and understands Jira tickets — extracts summary, acceptance criteria, scope, blockers, and clarification questions. Use when the user pastes a Jira issue, shares a ticket key/URL, asks to analyze requirements, or wants to know if a story is clear enough to implement.
license: MIT
metadata:
  version: "1.0"
  author: esfera
  domains: '["Jira","Requirements"]'
  relatedSkills: '["salesforce-code-write","salesforce-test-work"]'
---

# Jira Ticket Analyze

Turn a Jira issue into a clear requirements brief for implementation or QA.

## When to use

- User pastes a Jira description, AC, or comments
- User gives a ticket key/URL and asks what it means
- Need to decide if work is implementable vs needs clarification

## Inputs to collect

Prefer reading from the ticket (or user paste):

- Key, summary, status, labels
- Description
- Acceptance criteria (field or section in description)
- Recent comments (treat human answers as locked decisions)
- Attachments / linked Confluence or designs (titles at minimum)

## Clarity rules

Set **clear to implement** when the ticket identifies:

1. Target object / area
2. What to create or change
3. Expected behavior **or** explicit acceptance criteria covering that

Prefer reasonable defaults over questions for minor details (layout placement, naming style, docs/training).

Set **not clear** only for true blockers:

- Missing object / area
- No concrete change
- No behavior or AC
- Conflicting requirements

Never invent acceptance criteria that are not in the ticket or comments.

If comments already answered a question, do not re-ask it.

## Output format

Produce this structure:

```markdown
## Ticket
- Key: ...
- Summary: ...
- Status: ...

## Understood requirement
<1–3 sentences restating the ask>

## Acceptance criteria
- [ ] ...
- [ ] ...

## In scope
- ...

## Out of scope / assumptions
- ...

## Clarity
- Ready: yes | no
- Confidence: 0.0–1.0

## Clarification questions
(empty list if Ready=yes)
1. ...

## Suggested next skill
- salesforce-code-write | salesforce-test-work | github-workflow | (other)
```

## Salesforce-oriented defaults

When the domain is Salesforce and AC are thin but intent is clear, note defaults rather than blocking:

- Prefer permission sets over profiles
- Prefer extending existing fields over near-duplicates
- v1 allowlist often: fields, validation rules, record-triggered Flows, Apex/triggers, LWC, permission sets

## Additional resources

- Extraction checklist: [references/EXTRACTION_CHECKLIST.md](references/EXTRACTION_CHECKLIST.md)
