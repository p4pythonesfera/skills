# Salesforce Agent Skills

Portable [Agent Skills](https://agentskills.io/) for Salesforce delivery work — from reading a Jira ticket, to writing Salesforce code, testing it, and opening a GitHub PR.

Works with **Cursor**, **Claude Code**, **Codex / OpenAI**, **GitHub Copilot** (where skills are supported), **Agentforce Vibes**, and any client that follows the open Agent Skills specification.

Inspired by [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills).

---

## Project overview

| Item | Detail |
|------|--------|
| **Repo path** | `/home/esfera/sf-agent-skills` (sibling of Agent Nova / `gaurav`) |
| **Purpose** | Shareable Salesforce + delivery skills, not locked to one app |
| **Format** | Open [Agent Skills](https://agentskills.io/specification) (`SKILL.md` per skill) |
| **Independence** | Standalone library — use in any project |
| **Agent Nova** | Can also consume these skills without owning them (see [docs/AGENT_NOVA.md](docs/AGENT_NOVA.md)) |
| **License** | MIT |

### What problem this solves

AI coding tools are general-purpose. Skills package **your** workflows, standards, and checklists so agents behave the same way in Cursor, Claude, Codex, Copilot, or Agent Nova.

### Suggested end-to-end flow

```text
jira-ticket-analyze
        ↓
salesforce-code-write  (+ salesforce-coding-standards / salesforce-apex-author)
        ↓
salesforce-test-work
        ↓
github-workflow
```

---

## Repository structure

```text
sf-agent-skills/
├── README.md                 # This file — project details + how to create skills
├── LICENSE
├── .gitignore
├── docs/
│   ├── AUTHORING.md          # Extra authoring notes
│   └── AGENT_NOVA.md         # How Agent Nova consumes this repo
└── skills/                   # One folder = one skill
    ├── jira-ticket-analyze/
    │   ├── SKILL.md          # Required — instructions + YAML frontmatter
    │   ├── references/       # Optional — deep docs
    │   ├── assets/           # Optional — templates / schemas
    │   └── scripts/          # Optional — helper scripts
    ├── salesforce-code-write/
    ├── salesforce-apex-author/
    ├── salesforce-coding-standards/
    ├── salesforce-test-work/
    └── github-workflow/
```

### Skill folder rules

| Path | Required? | Purpose |
|------|-----------|---------|
| `SKILL.md` | **Yes** | Metadata + instructions the agent loads |
| `references/` | No | Long docs, checklists (loaded on demand) |
| `assets/` | No | Templates, sample metadata, schemas |
| `scripts/` | No | Executable helpers (Python, Bash, JS, …) |

---

## Available skills

| Skill | What it does |
|-------|----------------|
| [`jira-ticket-analyze`](skills/jira-ticket-analyze/) | Reads Jira tickets; extracts AC, scope, blockers, clarity |
| [`salesforce-code-write`](skills/salesforce-code-write/) | Implements Salesforce metadata/code from a clear requirement |
| [`salesforce-apex-author`](skills/salesforce-apex-author/) | Deep Apex / trigger authoring patterns |
| [`salesforce-coding-standards`](skills/salesforce-coding-standards/) | Enforces Apex, Flow, LWC, field, VR, permission-set standards |
| [`salesforce-test-work`](skills/salesforce-test-work/) | Apex tests, AC test matrix, QA report |
| [`github-workflow`](skills/github-workflow/) | Branches, commits, PRs, review feedback, CI |

---

## How to install / use

### After the repo is on GitHub

```bash
npx skills add <your-org>/sf-agent-skills
```

### Local clone

```bash
git clone <your-repo-url> ~/sf-agent-skills
```

Point your AI client at the `skills/` directory, or copy/symlink individual skills:

| Client | Typical skills path |
|--------|---------------------|
| Cursor (project) | `.cursor/skills/<skill-name>/` |
| Cursor (personal) | `~/.cursor/skills/<skill-name>/` |
| Claude Code | Claude Code skills / plugin docs |
| Codex | Codex skills docs |

### With Agent Nova

Keep this repo **outside** Agent Nova. Use a sibling path, git submodule, or `npx skills add`. Details: [docs/AGENT_NOVA.md](docs/AGENT_NOVA.md).

---

## How to create your own skill

Follow these steps inside this repository.

### Step 1 — Pick a name

- Lowercase letters, numbers, and hyphens only
- Must match the folder name and the `name` field in `SKILL.md`
- Prefer **domain-action** names

Good: `salesforce-flow-generate`, `confluence-page-summarize`  
Bad: `helper`, `utils`, `MySkill`, `salesforce--flow`

### Step 2 — Create the folder

```bash
cd /home/esfera/sf-agent-skills

mkdir -p skills/my-skill-name/{references,assets,scripts}
```

### Step 3 — Create `SKILL.md` (required)

Create `skills/my-skill-name/SKILL.md`:

```markdown
---
name: my-skill-name
description: Does X and Y. Use when the user asks about Z or mentions keywords.
license: MIT
metadata:
  version: "1.0"
  author: esfera
---

# My Skill Name

## When to use

- Situation 1
- Situation 2

## Instructions

1. Step one
2. Step two
3. Step three

## Output format

Describe what the agent should return.

## Additional resources

- Details: [references/REFERENCE.md](references/REFERENCE.md)
```

**Frontmatter rules**

| Field | Required | Notes |
|-------|----------|-------|
| `name` | Yes | Same as folder name; max 64 chars |
| `description` | Yes | WHAT + WHEN; third person; include trigger keywords; max 1024 chars |
| `license` | No | e.g. `MIT` |
| `metadata` | No | version, author, related skills, etc. |

**Writing tips**

- Keep `SKILL.md` under ~500 lines
- Put long detail in `references/` and link it one level deep
- Be specific in `description` — agents use it to decide when to load the skill
- Copy an existing skill (e.g. `jira-ticket-analyze`) if you want a working template

### Step 4 — Add optional files

```bash
# Deep documentation
skills/my-skill-name/references/REFERENCE.md

# Templates / sample files
skills/my-skill-name/assets/...

# Scripts the agent can run
skills/my-skill-name/scripts/helper.py
```

### Step 5 — Register the skill in this README

Add a row to the **Available skills** table above:

```markdown
| [`my-skill-name`](skills/my-skill-name/) | Short description of when to use it |
```

### Step 6 — Validate mentally (checklist)

- [ ] Folder name == `name` in frontmatter
- [ ] Description includes what + when + keywords
- [ ] Instructions are step-by-step and actionable
- [ ] References are linked from `SKILL.md` (one level deep)
- [ ] README table updated
- [ ] No secrets or credentials in the skill

### Step 7 — Commit

```bash
git add skills/my-skill-name README.md
git commit -m "Add my-skill-name skill."
```

### Example: minimal new skill

```bash
mkdir -p skills/salesforce-flow-generate/{references,assets}

cat > skills/salesforce-flow-generate/SKILL.md << 'EOF'
---
name: salesforce-flow-generate
description: Generates record-triggered Salesforce Flows that follow team standards. Use when the user asks to create or update a Flow, automation, or .flow-meta.xml.
license: MIT
metadata:
  version: "1.0"
  author: esfera
---

# Salesforce Flow Generate

## Instructions

1. Load skill `salesforce-coding-standards` and apply FLOW-* rules.
2. Confirm object, entry conditions, and actions.
3. Author bulk-safe Flow XML (no Get/DML inside loops).
4. Add fault paths for create/update/delete elements.
5. Report files created and open questions.
EOF
```

Then add it to the skills table and commit.

More authoring notes: [docs/AUTHORING.md](docs/AUTHORING.md) · Spec: [agentskills.io/specification](https://agentskills.io/specification)

---

## Contributing

1. Create or improve a skill under `skills/`
2. Update this README's skills table
3. Keep skills portable (no hard dependency on Agent Nova internals)
4. Open a PR (or push to your GitHub remote when configured)

---

## Related docs

| Doc | Contents |
|-----|----------|
| [docs/AUTHORING.md](docs/AUTHORING.md) | Skill authoring checklist |
| [docs/AGENT_NOVA.md](docs/AGENT_NOVA.md) | Using this library from Agent Nova |
| [agentskills.io](https://agentskills.io/) | Open Agent Skills overview |
| [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) | Salesforce's official skills library (reference) |

---

## License

MIT — see [LICENSE](LICENSE).
