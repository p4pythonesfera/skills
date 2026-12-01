# Salesforce Coding Standards

Agent Nova reads this file when it designs, reviews, and fixes code.

Rule format: `- **ID** LEVEL [auto]: text`

- **MUST** rules are blocking: a violation fails code review until it is fixed.
- **SHOULD** rules are informational: violations are reported but do not block the PR.
- **[auto]** rules are also checked automatically by `packages/integrations/standards_check.py`.
  Removing an `[auto]` rule from this file turns its automatic check off.

Edit this file to change the standards. Keep each rule on one line and keep the IDs stable.

## Apex

- **APEX-01** MUST [auto]: Every top-level Apex class declares `with sharing` or `inherited sharing`. Use `without sharing` only with a comment on the line above explaining why.
- **APEX-02** MUST [auto]: Test classes are annotated `@isTest`, are named `<ClassUnderTest>Test`, and every test method contains at least one assertion (`Assert.*` or `System.assert*`).
- **APEX-03** MUST: Code is bulkified — no SOQL, SOSL, or DML inside loops; process collections, not single records.
- **APEX-04** MUST: Enforce CRUD and field-level security: use `WITH USER_MODE` in SOQL and `AccessLevel.USER_MODE` / `Security.stripInaccessible` for DML on user-supplied data.
- **APEX-05** MUST [auto]: No hardcoded Salesforce record IDs, user IDs, or profile IDs. Query them or use Custom Metadata / Custom Settings.
- **APEX-06** SHOULD [auto]: No `System.debug` statements in non-test classes.
- **APEX-07** SHOULD: Class names are PascalCase and end with a role suffix: `Service` (business logic), `Handler` (trigger logic), `Selector` (queries), `Controller` (UI), `Batch`, `Queueable`, `Scheduler`, or `Test`.
- **APEX-08** SHOULD: Methods are camelCase verbs, variables are camelCase nouns, constants are UPPER_SNAKE_CASE.
- **APEX-09** SHOULD: Every public class and public method has an ApexDoc comment (`/** ... */`) describing purpose, params, and return value.
- **APEX-10** MUST: No empty `catch` blocks; log or rethrow exceptions with context.
- **APEX-11** SHOULD: Test classes create their own data (no `SeeAllData=true`), use `Test.startTest()` / `Test.stopTest()`, and cover bulk (200 records) and negative cases.

## Triggers

- **TRIG-01** SHOULD [auto]: Triggers contain no business logic — only a call to a handler class (for example `AccountTriggerHandler.handle(Trigger.new, Trigger.oldMap, Trigger.operationType)`).
- **TRIG-02** MUST: One trigger per object, named `<Object>Trigger` (for example `AccountTrigger`).

## Flows

- **FLOW-01** SHOULD: Flow API names follow `<Object>_<Purpose>` in PascalCase with underscores (for example `Account_Customer_Tier_Assignment`).
- **FLOW-02** SHOULD [auto]: Every Flow has a `<description>`.
- **FLOW-03** MUST: No Get, Create, Update, or Delete Records elements inside a Loop; collect records and do one bulk operation after the loop.
- **FLOW-04** SHOULD: Record-changing elements have a fault path that surfaces or logs the error.
- **FLOW-05** MUST [auto]: No hardcoded record IDs in Flow formulas, filters, or assignments.

## Lightning Web Components

- **LWC-01** SHOULD: Component folders are camelCase (for example `accountSummary`).
- **LWC-02** SHOULD [auto]: No `console.log` statements in committed code.
- **LWC-03** SHOULD: Use Lightning Data Service / `@wire` before writing custom Apex for simple record reads.

## Custom fields

- **FIELD-01** MUST [auto]: Custom field API names are words in PascalCase joined by underscores and end in `__c` (for example `Customer_Tier__c`).
- **FIELD-02** SHOULD [auto]: Every custom field has a `<description>` explaining its business purpose.
- **FIELD-03** SHOULD: Fields shown to users have `<inlineHelpText>`.
- **FIELD-04** SHOULD: Reuse an existing field instead of creating a near-duplicate; extend picklist values on the existing field.

## Validation rules

- **VR-01** SHOULD: Validation rule names describe the condition in PascalCase with underscores (for example `Customer_Tier_Required_For_Customer`).
- **VR-02** MUST [auto]: Every validation rule has a non-empty `<errorMessage>` that tells the user how to fix the problem.
- **VR-03** SHOULD: Validation rules have a `<description>` and set `<errorDisplayField>` when the error relates to one field.

## Permission sets

- **PERM-01** SHOULD: Grant access through permission sets, not profiles. Name them by purpose (for example `Account_Customer_Tier_Edit`).
- **PERM-02** MUST: Grant the minimum access needed — no "Modify All Data" or "View All Data" in feature permission sets.
