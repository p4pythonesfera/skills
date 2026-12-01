---
name: salesforce-code-write
description: Writes Salesforce implementation code and metadata from a clear requirement or design — Apex, triggers, Flows, LWC, custom fields, validation rules, and permission sets. Use when the user asks to implement a story, generate force-app metadata, build Salesforce features, or write SFDX project files.
license: MIT
metadata:
  version: "1.0"
  author: esfera
  domains: '["Salesforce","Implementation"]'
  relatedSkills: '["salesforce-coding-standards","salesforce-apex-author","salesforce-test-work","jira-ticket-analyze"]'
---

# Salesforce Code Write

Turn a clear requirement (or Jira analysis) into Salesforce metadata under `force-app/`.

## When to use

- Implement a ticket / feature in Salesforce
- Generate or update SFDX source (Apex, Flow, LWC, fields, VRs, permission sets)
- Continue after design or requirements are approved

## Related skills (load as needed)

1. `jira-ticket-analyze` — if input is a raw Jira ticket
2. `salesforce-coding-standards` — always apply while authoring
3. `salesforce-apex-author` — for Apex/trigger deep patterns
4. `salesforce-test-work` — after code is written

## Required inputs

Gather or infer before writing:

- Target object(s) and behavior
- Metadata types to create/change
- Acceptance criteria (or equivalent)
- Org/project conventions (API names, existing handlers/selectors)

If a blocker is missing (no object, no behavior, conflicting AC), stop and ask — do not invent scope.

## Default allowlist (v1)

In scope:

- Custom fields
- Validation rules
- Record-triggered Flows
- Apex classes / triggers
- Lightning Web Components
- Permission sets

Out of scope unless explicitly requested:

- Production deploy / merge
- Sharing / OWD redesign
- Destructive deletes
- Profiles as the primary access model (prefer permission sets)

## Workflow

### 1. Plan

Produce a short metadata plan:

```text
- MetadataType | API Name | Object (if any) | Purpose
```

Prefer the smallest set that satisfies acceptance criteria.

### 2. Author

For each plan item:

1. Apply `salesforce-coding-standards`
2. Match existing project patterns (handler framework, naming, folder layout)
3. Emit SFDX paths under `force-app/main/default/...`
4. Include `-meta.xml` where required
5. For Apex, follow `salesforce-apex-author`

### 3. Wire access

- Grant field/object access via permission sets (least privilege)
- Do not hardcode record IDs, user IDs, or profile IDs

### 4. Tests

Hand off to `salesforce-test-work` (or author Apex tests inline if this is a small change).

### 5. Report

```text
Implemented:
- <path> — what it does

Standards applied: APEX-*, FLOW-*, FIELD-*, ...

Open questions / risks:
- ...
```

## Authoring tips by type

| Type | Guidance |
|------|----------|
| CustomField | PascalCase words + `__c`; description required |
| ValidationRule | Clear error message; set errorDisplayField when single-field |
| Flow | No DML/Get inside loops; fault paths; no hardcoded IDs |
| Apex | `with sharing`; bulkify; USER_MODE; handler for triggers |
| LWC | camelCase folder; prefer LDS/`@wire` for simple reads |
| PermissionSet | Purpose-named; minimum access only |

## Additional resources

- Metadata path map: [references/METADATA_PATHS.md](references/METADATA_PATHS.md)
- Standards: skill `salesforce-coding-standards`
