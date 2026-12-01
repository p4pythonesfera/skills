# Using these skills with Agent Nova

Agent Nova (`gaurav`) and this skills library are **separate**. That keeps skills portable for Cursor, Claude, Codex, Copilot, and other clients, while Agent Nova can still reuse them.

## Recommended layouts

### Option A — Sibling folders (local)

```
/home/esfera/
├── gaurav/              # Agent Nova
└── sf-agent-skills/     # This repo
```

Agent Nova can read skill content by absolute or relative path, for example:

```text
../sf-agent-skills/skills/salesforce-coding-standards/references/CODING_STANDARDS.md
```

### Option B — Git submodule / subtree

Inside Agent Nova:

```bash
git submodule add <skills-repo-url> vendor/sf-agent-skills
```

Then point Agent Nova config (for example `coding_standards_path`) at:

```text
vendor/sf-agent-skills/skills/salesforce-coding-standards/references/CODING_STANDARDS.md
```

### Option C — Install via Agent Skills clients

For IDE agents working on Agent Nova code:

```bash
npx skills add <your-org>/sf-agent-skills
```

This loads skills into the AI client; it does not require changing Agent Nova Python packages.

## Mapping to Agent Nova roles

| Agent Nova role | Related skill(s) |
|-----------------|------------------|
| Requirement Analyst | `jira-ticket-analyze` |
| Salesforce Developer | `salesforce-code-write`, `salesforce-apex-author`, `salesforce-coding-standards` |
| Code Reviewer | `salesforce-coding-standards` |
| QA Engineer | `salesforce-test-work` |
| Solution Architect | `salesforce-coding-standards`, `jira-ticket-analyze` |
| (PR / delivery) | `github-workflow` |

Agent Nova Python agents remain orchestration code. These skills are the portable knowledge/workflows those agents (and other AI tools) can follow.

## Sync rule of thumb

- Change standards/workflows **here** first.
- Point Agent Nova at this repo (path, submodule, or published GitHub URL).
- Avoid duplicating long rule text inside `packages/agents/` when a skill already owns it.
