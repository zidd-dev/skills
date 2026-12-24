# Claude skills

This repository holds my Claude skills. Each skill lives in its own folder under `skills/`, with a `SKILL.md` that tells Claude what the skill does and when to use it.

## Skills

| Skill | What it does |
|---|---|
| [ui-kit-lint-rule](skills/ui-kit-lint-rule/SKILL.md) | Turns a UI kit usage or placement rule into an ESLint rule with a fix-it message and tests. |

## Installing a skill

Copy the skill's folder into one of these places:

- `~/.claude/skills/` to use it in every project
- `<your-project>/.claude/skills/` to use it in one project only

For example:

```sh
cp -r skills/ui-kit-lint-rule ~/.claude/skills/
```

Claude Code picks the skill up the next time it starts.

## Adding a skill

Make a new folder under `skills/` named after the skill, put its `SKILL.md` inside, and add a line to the table above.
