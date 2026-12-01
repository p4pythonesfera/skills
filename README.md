# Salesforce Agent Skills

Portable [Agent Skills](https://agentskills.io/) for Salesforce development. Works with Cursor, Claude Code, Codex/OpenAI, GitHub Copilot (where skills are supported), Agentforce Vibes, and any client that follows the open Agent Skills specification.

This library is **independent** of Agent Nova. You can use it alone in any project, and Agent Nova can also consume these skills.

Inspired by [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills).

## Structure

```
sf-agent-skills/
├── skills/                          # One folder per skill
│   ├── salesforce-coding-standards/
│   │   ├── SKILL.md                 # Required
│   │   ├── references/              # Optional deep docs
│   │   └── assets/                  # Optional templates/schemas
│   └── salesforce-apex-author/
│       ├── SKILL.md
│       ├── references/
│       └── assets/
├── docs/
│   ├── AUTHORING.md                 # How to add a new skill
│   └── AGENT_NOVA.md                # Using these skills from Agent Nova
└── README.md
```

## Install (standalone)

### Cursor / Claude Code / Codex / OpenCode

After this repo is on GitHub:

```bash
npx skills add <your-org>/sf-agent-skills
```

Or clone and point your client at the local `skills/` directory:

```bash
git clone <your-repo-url> ~/sf-agent-skills
```

### Manual use in any project

Copy or symlink a skill folder into a location your AI client loads:

| Client | Typical skills path |
|--------|---------------------|
| Cursor (project) | `.cursor/skills/<skill-name>/` |
| Cursor (personal) | `~/.cursor/skills/<skill-name>/` |
| Claude Code | follow Claude Code skills/plugin docs |
| Codex | follow Codex skills docs |

## Skills

| Skill | When to use |
|-------|-------------|
| [`salesforce-coding-standards`](skills/salesforce-coding-standards/) | Enforce Apex, Trigger, Flow, LWC, field, validation rule, and permission-set standards |
| [`salesforce-apex-author`](skills/salesforce-apex-author/) | Author or refactor Apex classes/triggers that follow those standards |

## Agent Nova

These skills can be used from Agent Nova without living inside the Agent Nova repo. See [docs/AGENT_NOVA.md](docs/AGENT_NOVA.md).

## Authoring a new skill

See [docs/AUTHORING.md](docs/AUTHORING.md). Follow the [Agent Skills specification](https://agentskills.io/specification).

## License

MIT — see [LICENSE](LICENSE).
