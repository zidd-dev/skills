# Skills

Agent skills for Claude Code and other AI coding agents. Each skill is a folder with a `SKILL.md` file: YAML frontmatter that says what the skill does and when to use it, followed by the instructions the agent follows.

## Available skills

| Skill | Description |
|---|---|
| [`ui-kit-lint-rule`](skills/ui-kit-lint-rule/SKILL.md) | Turns a UI kit usage or placement rule into an ESLint rule with a fix-it error message and tests. |

## Installation

### With the skills CLI

Install with [`skills`](https://github.com/vercel-labs/skills), the open skills CLI:

```sh
# Pick skills interactively
npx skills add zidd-dev/skills

# Install one skill for Claude Code
npx skills add zidd-dev/skills --skill ui-kit-lint-rule -a claude-code

# Install for your user instead of the current project
npx skills add zidd-dev/skills --skill ui-kit-lint-rule -a claude-code -g
```

Skills install into the current project by default. Use `-g` to install them for every project.

This repository is private, so you need read access to `zidd-dev/skills`. If the CLI can't reach it, pass a GitHub token that can read the repo:

```sh
GH_TOKEN=$(gh auth token) npx skills add zidd-dev/skills
```

### Manually

Clone the repository and copy the skill folder into your skills directory:

```sh
git clone https://github.com/zidd-dev/skills.git
cp -r skills/skills/ui-kit-lint-rule ~/.claude/skills/            # every project
cp -r skills/skills/ui-kit-lint-rule <project>/.claude/skills/    # one project
```

Claude Code loads new skills the next time it starts.

## Repository layout

```
skills/
└── <skill-name>/
    ├── SKILL.md       # required: frontmatter and instructions
    └── ...            # optional: scripts, references, assets
```

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md`. Use lowercase and hyphens for the folder name, and keep it the same as the `name` field.
2. Start the file with frontmatter:

   ```markdown
   ---
   name: my-skill
   description: What the skill does and when the agent should use it.
   ---

   # My skill

   Instructions the agent follows when the skill is active.
   ```

   The `description` decides when the agent picks the skill up, so name the tasks and phrases that should trigger it.
3. Keep `SKILL.md` focused. Put long reference material or scripts in extra files next to it and link to them.
4. Add the skill to the table in [Available skills](#available-skills).

`npx skills init my-skill` creates a starter `SKILL.md` if you prefer a template.
