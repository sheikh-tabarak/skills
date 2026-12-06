# Skills

Reusable skills for AI coding agents.

## Skills Guru

[Skills Guru](skills/skills-guru/SKILL.md) checks new requests for work that could benefit from a specialist skill. It uses Vercel's `find-skills` workflow, ranks direct matches by install count, reviews the selected source, and applies the skill to the task.

### Set up Antigravity

From the target workspace root, run:

```sh
npx skills add sheikh-tabarak/skills --skill skills-guru --agent antigravity
```

For consistent activation in new conversations, add the following as an **Always On** workspace rule in Antigravity. A workspace install and rule apply to that workspace. To opt in across workspaces, install Skills Guru globally with `-g` and add the instruction to your global rules.

> Before starting work on each new user message, evaluate whether it introduces actionable work that could benefit from a specialized skill. For qualifying requests, load and follow `skills-guru` before planning or executing the task. Reuse a compatible selection on follow-ups. Handle greetings, status checks, and straightforward edits directly. If the skill is unavailable, continue with the user's request.

### Check the setup

| Scenario | Expected behavior |
| --- | --- |
| Start a fresh conversation and ask for a technical SEO audit | Skills Guru loads before work begins and searches for relevant skills. |
| Ask to integrate a social platform, automate posting, and check indexing | The agent identifies distinct workflows and shares a selection where it covers multiple tasks. |
| Ask a follow-up about the same audit | The agent reuses the compatible selection without another search. |
| The most-installed result is irrelevant or fails source review | The agent skips it and checks the next qualifying candidate, or proceeds directly. |
| Antigravity requests install approval | The agent asks for the selected skill only if it is important to the deliverable. |

## Install other skills

List the available skills with:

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
