# Test matrix template

```markdown
| ID | Acceptance criterion | Scenario | Type | Expected result | Status |
|----|----------------------|----------|------|-----------------|--------|
| AC1 | ... | Happy path | Apex | ... | pending |
| AC1 | ... | Invalid input rejected | Apex/manual | ... | pending |
| AC2 | ... | Bulk 200 records | Apex | ... | pending |
```

## Scenario ideas by metadata

| Metadata | Positive | Negative | Bulk/edge |
|----------|----------|----------|-----------|
| Custom field | Value saves / displays | Required/blank rules | Large text / picklist values |
| Validation rule | Valid save | Error message shown | Mixed valid/invalid in bulk |
| Flow | Trigger path completes | Fault path surfaces error | Many records in one transaction |
| Apex/trigger | Service outcome | Guard clauses | 200-record trigger batch |
| LWC | Renders / action works | Empty/error state | Slow/@wire error |
| Permission set | User can access | User without PS denied | — |
