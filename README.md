# agent-skills

Custom agent skills for AI coding assistants, shared across Ironside's engineering team. Install with the `npx skills` CLI.

## Install

```bash
# Install all skills
npx skills add ironside-hq/agent-skills

# Install only the Linear issues skill
npx skills add ironside-hq/agent-skills --skill linear-issues

# Install to a specific agent
npx skills add ironside-hq/agent-skills --skill linear-issues -a claude-code
```

## Available Skills

| Skill          | Description                                                                                       |
| -------------- | --------------------------------------------------------------------------------------------------- |
| `linear-issues` | Create Ironside Linear issues following team templates, hierarchy, and review/QA assignment rules |

## Skills Structure

```
skills/
└── linear-issues/
    ├── SKILL.md                      ← skill entry point (loaded by npx skills)
    ├── references/
    │   ├── linear-workflow.md        ← normative digest of the team's Linear rules
    │   └── mermaid-linear.md         ← mermaid compatibility rules for Linear's renderer
    └── assets/
        ├── feature.md                ← issue templates (Spanish — team's ticket language)
        ├── bug.md
        ├── improvement.md
        ├── caso-de-uso.md
        └── qa-testing.md
```

## Source of truth (per skill)

Each skill's `references/` digest is sourced from a specific normative document; check that skill's `SKILL.md` for its source. For `linear-issues`, that source is the team's process document in Notion, **"Gestión del trabajo en Linear - Ironside"** (IRO-18). On any conflict, the Notion document governs; update the skill when that document's version changes.

## License

Apache-2.0
