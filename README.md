# Salesforce Agent Skills

Portable [Agent Skills](https://agentskills.io/) for Salesforce delivery work. Works with Cursor, Claude Code, Codex/OpenAI, GitHub Copilot (where skills are supported), Agentforce Vibes, and any client that follows the open Agent Skills specification.

This library is **independent** of Agent Nova. You can use it alone in any project, and Agent Nova can also consume these skills.

Inspired by [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills).

## Structure

```
sf-agent-skills/
├── skills/                          # One folder per skill
│   ├── jira-ticket-analyze/
│   ├── salesforce-code-write/
│   ├── salesforce-apex-author/
│   ├── salesforce-coding-standards/
│   ├── salesforce-test-work/
│   └── github-workflow/
├── docs/
│   ├── AUTHORING.md
│   └── AGENT_NOVA.md
└── README.md
```

## Suggested workflow

```text
jira-ticket-analyze
        ↓
salesforce-code-write  (+ salesforce-coding-standards / salesforce-apex-author)
        ↓
salesforce-test-work
        ↓
github-workflow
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

| Client | Typical skills path |
|--------|---------------------|
| Cursor (project) | `.cursor/skills/<skill-name>/` |
| Cursor (personal) | `~/.cursor/skills/<skill-name>/` |
| Claude Code | follow Claude Code skills/plugin docs |
| Codex | follow Codex skills docs |

## Skills

| Skill | When to use |
|-------|-------------|
| [`jira-ticket-analyze`](skills/jira-ticket-analyze/) | Read and understand Jira tickets; extract AC, blockers, clarity |
| [`salesforce-code-write`](skills/salesforce-code-write/) | Implement Salesforce metadata/code from a clear requirement |
| [`salesforce-apex-author`](skills/salesforce-apex-author/) | Deep Apex/trigger authoring patterns |
| [`salesforce-coding-standards`](skills/salesforce-coding-standards/) | Enforce Apex, Flow, LWC, field, VR, permission-set standards |
| [`salesforce-test-work`](skills/salesforce-test-work/) | Apex tests, AC test matrix, QA report before merge |
| [`github-workflow`](skills/github-workflow/) | Branches, commits, PRs, review feedback, CI on GitHub |

## Agent Nova

These skills can be used from Agent Nova without living inside the Agent Nova repo. See [docs/AGENT_NOVA.md](docs/AGENT_NOVA.md).

## Authoring a new skill

See [docs/AUTHORING.md](docs/AUTHORING.md). Follow the [Agent Skills specification](https://agentskills.io/specification).

## License

MIT — see [LICENSE](LICENSE).
