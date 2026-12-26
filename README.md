# Skills

Reusable skills for AI coding agents.

## Skills Compass

[Skills Compass](skills/skills-compass/SKILL.md) checks new requests for work that could benefit from a specialist skill. It uses Vercel's `find-skills` workflow, ranks direct matches by install count, reviews the selected source, and applies the skill to the task.

### Install for your agent

Run this from the project root. Replace `<agent-id>` with your host's CLI ID.

```sh
npx skills add sheikh-tabarak/skills --skill skills-compass --agent <agent-id>
```

| Agent | CLI ID | Persistent project instructions |
| --- | --- | --- |
| Claude Code | `claude-code` | `CLAUDE.md` |
| Cursor | `cursor` | An Always Apply project rule |
| Codex | `codex` | `AGENTS.md` |
| Antigravity | `antigravity` | An Always On workspace rule |

For other hosts, see the [Skills CLI supported agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md#supported-agents). Add `-g` only if you want a global install and the host supports it.

### Activate in fresh conversations

Add this instruction to the host's persistent rules. Automatic invocation depends on the host loading those rules and supporting Agent Skills. You can also ask the agent to use Skills Compass explicitly.

> Before starting work on each new user message, evaluate whether it introduces actionable work that could benefit from a specialized skill. For qualifying requests, load and follow `skills-compass` before planning or executing the task. Reuse a compatible selection on follow-ups. Handle greetings, status checks, and straightforward edits directly. If the skill is unavailable, continue with the user's request.

### Check the setup

Run these checks in your agent after both setup steps. Inspect the search, selected source and revision, any approval, and the file loaded by the agent.

| Scenario | Expected behavior |
| --- | --- |
| Start a fresh conversation and ask for a technical SEO audit | Skills Compass loads before work begins and searches for relevant skills. |
| Ask to integrate a social platform, automate posting, and check indexing | The agent identifies distinct workflows and shares a selection where it covers multiple tasks. |
| Ask a follow-up about the same audit | The agent reuses the compatible selection without another search. |
| The most-installed result is irrelevant or fails source review | The agent skips it and checks the next qualifying candidate, or proceeds directly. |
| The host requests install approval | The agent pauses dependent work until approval. If declined, it continues without the skill. |
| Ask for a simple button color change in a fresh conversation | The agent makes the edit directly without searching or installing. |
| A same-named installed skill has a different or unknown source | The agent leaves it in place and skips that candidate. |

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
