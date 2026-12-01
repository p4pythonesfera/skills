# Authoring Skills

Follow the open [Agent Skills specification](https://agentskills.io/specification).

## Checklist for a new skill

1. Create `skills/<skill-name>/` where `<skill-name>` is lowercase, digits, and hyphens only.
2. Add required `SKILL.md` with YAML frontmatter:
   - `name` — must match the folder name
   - `description` — WHAT + WHEN, third person, include trigger keywords
3. Keep `SKILL.md` under ~500 lines. Put deep detail in `references/`.
4. Optional:
   - `scripts/` — executable helpers agents can run
   - `references/` — docs loaded on demand
   - `assets/` — templates, schemas, sample metadata
5. Link references one level deep from `SKILL.md`.
6. Update the skills table in the root `README.md`.

## Minimal `SKILL.md`

```markdown
---
name: my-skill-name
description: Does X and Y. Use when the user asks about Z or mentions keywords.
metadata:
  version: "1.0"
  author: your-org
---

# My Skill Name

## Instructions

1. Step one
2. Step two

## Additional resources

- Details: [references/REFERENCE.md](references/REFERENCE.md)
```

## Naming

Prefer domain-action names, similar to Salesforce's library:

- `salesforce-apex-author`
- `salesforce-flow-generate`
- `salesforce-lwc-review`

Avoid vague names like `helper`, `utils`, or `tools`.
