# Jira extraction checklist

Copy and fill while reading a ticket:

```text
[ ] Key and summary captured
[ ] Description sanitized / summarized
[ ] Acceptance criteria listed (or marked missing)
[ ] Comments reviewed for decisions
[ ] Attachments / links noted
[ ] Object / metadata types inferred
[ ] Blockers listed (or none)
[ ] Assumptions explicit
[ ] Ready yes/no decided with confidence
```

## Common AC sources

- Dedicated "Acceptance Criteria" field
- Description sections: `AC:`, `Acceptance Criteria`, `Definition of Done`
- Checklist items in description
- Confirmed decisions in comments

## Red flags (likely not ready)

- "Make it better" with no behavior
- Multiple conflicting approaches with no decision
- Missing object when Salesforce metadata is implied
- "Same as X" with no link or detail for X
