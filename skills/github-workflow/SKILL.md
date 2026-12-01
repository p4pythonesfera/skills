---
name: github-workflow
description: Handles GitHub development workflow — branches, commits, pull requests, PR descriptions, review comments, and CI status. Use when the user asks to create a branch, commit, open or update a PR, respond to review feedback, check checks, or work with GitHub issues/PRs.
license: MIT
metadata:
  version: "1.0"
  author: esfera
  domains: '["GitHub","DevOps"]'
  relatedSkills: '["salesforce-code-write","salesforce-test-work","jira-ticket-analyze"]'
---

# GitHub Workflow

Safe, consistent GitHub workflow for feature work tied to tickets.

## When to use

- Create/switch branches for a ticket
- Commit staged work with a clear message
- Open or update a pull request
- Triage review comments or failing checks
- Link work to a Jira key

## Safety rules

- Never update git config
- Never force-push to `main` / `master`
- Never skip hooks unless the user explicitly asks
- Do not commit secrets (`.env`, credentials, tokens)
- Only commit when the user asks to commit
- Only push / create PRs when the user asks

## Branch naming

Prefer:

```text
feature/<jira-key>-short-slug
fix/<jira-key>-short-slug
chore/<short-slug>
```

Examples: `feature/PROJ-123-customer-tier`, `fix/PROJ-456-null-guard`

## Commit messages

Concise, why-focused, 1–2 sentences. Include Jira key when known:

```text
PROJ-123: add Customer_Tier__c and validation on Account.

Enforce tier when Type is Customer so reporting stays consistent.
```

Or conventional style if the repo uses it:

```text
feat(account): add customer tier field (PROJ-123)
```

## Pull request workflow

1. Confirm branch is up to date with base (`main`/`master`/`develop` as applicable)
2. Push with upstream if needed
3. Open PR with:
   - Title including Jira key + short outcome
   - Summary of what changed and why
   - Test plan checklist
   - Link to Jira / related PRs

### PR body template

```markdown
## Summary
- <change 1>
- <change 2>

## Jira
- <KEY> — <summary>

## Test plan
- [ ] Apex tests pass (`sf apex run test` or CI)
- [ ] Acceptance criteria covered
- [ ] No secrets in diff
- [ ] Permission set access verified (if fields/objects added)
```

## Review feedback

For each comment:

1. Classify: blocking vs nit
2. Fix blocking items in code
3. Reply briefly on resolved threads
4. Re-run relevant tests / checks
5. Do not argue style nits if the repo standard is clear — match the repo

## CI failures

1. Read the failing check log
2. Identify root cause (compile, test, lint, permissions)
3. Fix in the branch
4. Push and re-check status
5. Summarize cause + fix in chat

## Working with `gh`

Prefer GitHub CLI when available:

```bash
gh pr create --title "..." --body "..."
gh pr view
gh pr checks
gh pr comment <n> --body "..."
```

## Additional resources

- Branch/PR checklist: [references/PR_CHECKLIST.md](references/PR_CHECKLIST.md)
