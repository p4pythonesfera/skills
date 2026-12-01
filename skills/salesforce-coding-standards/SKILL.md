---
name: salesforce-coding-standards
description: Enforces Salesforce coding standards for Apex, Triggers, Flows, LWC, custom fields, validation rules, and permission sets. Use when authoring, reviewing, designing, or fixing Salesforce metadata, or when the user mentions coding standards, with sharing, bulkification, CRUD/FLS, hardcoded IDs, or permission sets.
license: MIT
metadata:
  version: "1.0"
  author: esfera
  domains: '["Salesforce","Standards"]'
---

# Salesforce Coding Standards

Apply these rules whenever you design, generate, review, or fix Salesforce code and metadata.

## When to use

- Writing or reviewing Apex, Triggers, Flows, LWC
- Designing custom fields, validation rules, permission sets
- User asks to follow team/org Salesforce standards

## How to apply

1. Read the full rule list in [references/CODING_STANDARDS.md](references/CODING_STANDARDS.md).
2. Treat **MUST** rules as blocking — fix before shipping.
3. Treat **SHOULD** rules as strong guidance — report if violated.
4. Prefer fixing violations over documenting them as known issues.
5. Keep rule IDs stable when referencing findings (for example `APEX-01`, `TRIG-01`).

## Quick MUST checklist

- Apex: `with sharing` / `inherited sharing` unless justified; bulkify SOQL/DML; enforce CRUD/FLS (`WITH USER_MODE` / `USER_MODE`); no hardcoded IDs; no empty catches.
- Tests: `@isTest`, `<Class>Test` naming, assertions present.
- Triggers: one per object; no business logic in the trigger body — call a handler.
- Flows: no Get/Create/Update/Delete inside loops; no hardcoded IDs; fault paths for DML.
- Fields: PascalCase words + `__c`; meaningful descriptions.
- Validation rules: clear error messages telling the user how to fix.
- Permission sets: least privilege; prefer permission sets over profiles.

## Finding format

When reporting violations:

```text
- **ID** LEVEL: short description — file/path — how to fix
```

Example:

```text
- **APEX-01** MUST: Missing sharing declaration — AccountService.cls — add `with sharing`
```

## Additional resources

- Full standards: [references/CODING_STANDARDS.md](references/CODING_STANDARDS.md)
