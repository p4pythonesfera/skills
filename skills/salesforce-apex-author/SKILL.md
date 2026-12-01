---
name: salesforce-apex-author
description: Authors and refactors Salesforce Apex classes and triggers that follow team standards. Use when creating or updating Apex services, selectors, handlers, controllers, batch/queueable/schedulable classes, triggers, or when the user asks to generate .cls / .trigger metadata.
license: MIT
metadata:
  version: "1.0"
  author: esfera
  domains: '["Salesforce","Apex"]'
  relatedSkills: '["salesforce-coding-standards"]'
---

# Salesforce Apex Author

Generate production-oriented Apex and triggers aligned with team standards.

## Before authoring

1. Load and follow `salesforce-coding-standards`.
2. Confirm:
   - Class type (Service, Selector, Handler, Controller, Batch, Queueable, Scheduler, Test)
   - Target object(s) and business goal
   - New vs refactor
3. Discover existing patterns in the project (handler framework, selector style, naming).

## Defaults

- Sharing: `with sharing` (document any `without sharing`)
- Access: `public` unless packaging/`@RestResource` requires `global`
- Naming: PascalCase with role suffix (`AccountService`, `AccountTriggerHandler`)
- Methods: camelCase verbs; constants: UPPER_SNAKE_CASE
- ApexDoc on public classes and public methods
- Always create/update the matching test class (`<Class>Test`) with assertions

## Workflow

1. **Plan** — list classes/triggers/tests to create or change.
2. **Author** — emit `.cls` / `.cls-meta.xml` and/or `.trigger` / `.trigger-meta.xml`.
3. **Tests** — emit test class with own data (no `SeeAllData=true`), `Test.startTest`/`stopTest`, bulk + negative cases where relevant.
4. **Self-check** against standards:
   - No SOQL/DML in loops
   - CRUD/FLS enforced for user-facing data paths
   - No hardcoded IDs
   - Trigger only delegates to handler
5. **Report** — files created/updated, standards applied, open questions.

## Trigger pattern

One trigger per object; no business logic in the trigger:

```apex
trigger AccountTrigger on Account (before insert, before update, after insert, after update) {
    AccountTriggerHandler.handle(Trigger.new, Trigger.oldMap, Trigger.operationType);
}
```

## Service pattern (sketch)

```apex
/**
 * Business logic for Account customer-tier updates.
 */
public with sharing class AccountService {
    public static void applyCustomerTier(List<Account> accounts) {
        // bulk-safe logic; USER_MODE where appropriate
    }
}
```

## Additional resources

- Standards: use skill `salesforce-coding-standards` → [../salesforce-coding-standards/references/CODING_STANDARDS.md](../salesforce-coding-standards/references/CODING_STANDARDS.md)
- Template notes: [references/PATTERNS.md](references/PATTERNS.md)
