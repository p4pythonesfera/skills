---
name: salesforce-test-work
description: Plans and validates tests for Salesforce work — Apex tests, acceptance-criteria test matrix, negative/bulk cases, and manual QA scenarios. Use when the user asks to test a change, write Apex test classes, build a QA plan, verify acceptance criteria, or validate implementation before PR.
license: MIT
metadata:
  version: "1.0"
  author: esfera
  domains: '["Salesforce","QA","Testing"]'
  relatedSkills: '["salesforce-coding-standards","salesforce-code-write","jira-ticket-analyze"]'
---

# Salesforce Test Work

Prove the implementation meets acceptance criteria with automated and manual coverage.

## When to use

- After writing Salesforce code/metadata
- User asks for Apex tests, QA matrix, or test plan
- Before opening a PR / marking a ticket done

## Inputs

- Acceptance criteria (from Jira skill or user)
- Metadata / files changed
- Design notes (if any)
- Existing Apex test style in the repo

## Workflow

### 1. Build a test matrix from AC

For each acceptance criterion, add scenarios:

| AC | Positive | Negative | Bulk / edge | Type (Apex / manual) | Status |
|----|----------|----------|-------------|----------------------|--------|

Every AC must map to at least one scenario.

### 2. Apex tests (when `.cls` / triggers exist)

Follow `salesforce-coding-standards` test rules:

- Class named `<ClassUnderTest>Test`, annotated `@isTest`
- Create own data — no `SeeAllData=true`
- Use `Test.startTest()` / `Test.stopTest()` around the code under test
- Assert with `Assert.*` or `System.assert*`
- Cover bulk (often 200 records) and negative paths where relevant
- Prefer `WITH USER_MODE` paths consistent with production code

### 3. Metadata-only changes

If the change is fields / validation rules / Flows / permission sets without Apex:

- Still produce a manual/QA matrix from AC
- Note that zero Apex tests is acceptable when no Apex ships
- Call out Flow fault paths and validation negative cases explicitly

### 4. Execute / verify

Prefer project tooling when available:

```bash
sf apex run test --tests <ClassTest> --result-format human --wait 20
```

Or rely on CI / org test runs. Capture:

- Tests run / passed / failed
- Failures with class.method and message
- Coverage notes if required by the team

### 5. QA report

```markdown
## Result
PASS | FAIL — one-line summary

## AC coverage
- AC1: covered by ...
- AC2: ...

## Apex
- Run: N | Passed: N | Failed: N
- Failures: ...

## Manual scenarios
- [ ] ...

## Gaps / risks
- ...
```

Mark **FAIL** if:

- Any Apex test failure
- Any AC with no scenario
- Mandatory negative/bulk gap for risky automation (triggers, Flows with DML)

## Additional resources

- Matrix template: [references/TEST_MATRIX.md](references/TEST_MATRIX.md)
- Apex test patterns: skill `salesforce-apex-author` → patterns reference
