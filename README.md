# HOI4 AI Modding Skills

A **Hearts of Iron IV modding skill pack** written for AI assistants (Agent Skills / `SKILL.md` format), for use with Claude Code, Cherry Studio and other clients that support skills.

> AI agent skills for **Hearts of Iron IV** modding, targeting game version 1.19.2 (Operation Postern).

## Included Skills

| Skill | Description |
|---|---|
| [`hoi4-modding`](hoi4-modding/SKILL.md) | Write, modify and debug HOI4 mod code: focus trees, events, decisions, national spirits, technologies, states and provinces, country history, characters, localisation, scripted effects / triggers, `descriptor.mod`, and more |

## What the Skill Covers

- **Workflow**: understand the request → plan the structure → write code and localisation together → validate the scripts → self-check before delivery
- **Syntax reference** (`references/hoi4-syntax-reference.md`): every field for each system, common pitfalls, and the differences between versions 1.14 and 1.19
- **Game mechanics knowledge base** (`references/gameplay-*.md`): values and mechanics for eight topics: politics, industry, research, military, diplomacy, territory, characters and intelligence. Sourced from the hagane.works (钢之工坊) community, then checked and tested against 1.19.2. This keeps designs in line with how the game actually plays, not just syntactically valid.
- **Validation script** (`scripts/validate_hoi4_mod.py`): checks bracket matching, that all references resolve, event namespaces, integer IDs, localisation coverage and BOM encoding
- **Evaluation cases** (`evals/`): sample cases for testing whether the skill triggers and how good its output is

## Installation

### Claude Code

Copy the skill folder into your skills directory (the folder name must match the skill name):

```bash
# User level (available in all projects)
cp -r hoi4-modding ~/.claude/skills/

# Or project level (current project only)
mkdir -p .claude/skills && cp -r hoi4-modding .claude/skills/
```

### Cherry Studio

- Option 1: Settings → Skills → install using the GitHub link to `hoi4-modding/SKILL.md` in this repo
- Option 2: copy the `hoi4-modding/` folder into Cherry's skills directory (Windows: `%APPDATA%\CherryStudio\Data\Skills\`)

### Other Clients

For any client that supports Agent Skills (`SKILL.md`), put the whole `hoi4-modding/` folder into its skills directory. The YAML frontmatter in `SKILL.md` (name / description) already defines when the skill triggers.

## Usage Examples

Once installed, the skill triggers on its own during a normal conversation with the AI. For example:

- "Add an industry branch to my Germany focus tree"
- "Write a 1936 start event for this tag"
- "This HOI4 code throws errors (error.log attached), can you find what's wrong?"
- "Design a national spirit chain for material science, with values that fit 1.19 mechanics"

## Directory Structure

```
hoi4-ai-modding-skills/
└── hoi4-modding/                  # The skill itself (the whole folder is one skill)
    ├── SKILL.md                   # Skill definition (frontmatter describes trigger conditions)
    ├── references/                # Syntax reference + mechanics knowledge base
    ├── scripts/                   # Validation script
    └── evals/                     # Evaluation cases
```

## Notes and Acknowledgements

- The skill is written for AI assistants and communicates in Chinese by default. It targets game version **1.19.2 (Operation Postern)**. The code style is mostly compatible with 1.14–1.18, and the reference docs mark where versions differ.
- Game mechanics data comes from the hagane.works (钢之工坊) HOI4 modding community and was checked and tested against vanilla 1.19.2.
- This is an unofficial community project with no affiliation to Paradox Interactive. Copyright for Hearts of Iron IV and related content belongs to Paradox Interactive.

## License

[MIT License](LICENSE)
