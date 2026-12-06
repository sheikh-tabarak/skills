# Skills

Reusable skills for AI coding agents.

## Install

Once the first skill is published, list the available skills with:

```sh
npx skills add sheikh-tabarak/skills --list
```

To install a specific skill, replace `<skill-name>` with its name:

```sh
npx skills add sheikh-tabarak/skills --skill <skill-name>
```

## Repository layout

Each skill lives at `skills/<skill-name>/SKILL.md`. The file starts with YAML frontmatter containing `name` and `description`, followed by instructions for the agent. Supporting files live in the same skill directory.

See the [Agent Skills specification](https://agentskills.io/specification) and the [Skills CLI documentation](https://github.com/vercel-labs/skills).
