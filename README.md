# claude-skills

A collection of [Agent Skills](https://www.anthropic.com/news/agent-skills) for Claude, following the
[`anthropics/skills`](https://github.com/anthropics/skills) format.

A **skill** is a folder containing a `SKILL.md` file with YAML frontmatter and instructions that Claude
loads on demand to specialize its behavior for a task.

## Repository structure

```
.
├── README.md
├── template/
│   └── SKILL.md                       # starting point for new skills
└── skills/
    └── dish-image-organizer/
        └── SKILL.md
```

## Skills

| Skill | Description |
| --- | --- |
| [`dish-image-organizer`](skills/dish-image-organizer/SKILL.md) | Rename and sort a folder of food/dish photos into a consistent, predictable structure. |

## SKILL.md format

Each skill lives in its own folder under `skills/` and contains a `SKILL.md`. The frontmatter requires
only two fields:

```markdown
---
name: skill-name          # unique, lowercase, hyphens for spaces
description: What the skill does and when Claude should use it.
---

# Instructions

...
```

- **`name`** — a unique identifier (lowercase, hyphens for spaces).
- **`description`** — a complete description of what the skill does and when to use it. This is what
  Claude reads to decide whether to invoke the skill, so make the trigger conditions explicit.

The markdown body below the frontmatter holds the instructions, examples, and guidelines.

## Creating a new skill

1. Copy [`template/SKILL.md`](template/SKILL.md) into `skills/<your-skill-name>/SKILL.md`.
2. Fill in the `name` and `description` frontmatter.
3. Write the instructions in the body.
4. Add a row to the **Skills** table above.

## Using these skills

- **Claude Code** — place a skill folder under `.claude/skills/` in your project, or a plugin's `skills/` directory.
- **Claude.ai** — upload the skill in settings where Skills are supported.
- **API** — load the skill contents as part of your system prompt / tooling.

See the [Agent Skills documentation](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills) for details.
