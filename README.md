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

## SMT Trading (`skills/smt-trading`)

Multi-skill trading framework backed by public research and live systems.

### Bittensor (`TAO/USDT`) — [`skills/smt-trading/tao/`](skills/smt-trading/tao/SKILL.md)

Grounded in the public [sheikh-tabarak/TaoPulse](https://github.com/sheikh-tabarak/TaoPulse) repository (`1.42M+` real `1m` candles, `96+` verified events, `198` runtime enactments, and strict zero-look-ahead backtests).

| Skill | Purpose |
| --- | --- |
| [`smt-trading`](skills/smt-trading/SKILL.md) | Master orchestrator routing across assets and trading domains |
| [`smt-trading/tao`](skills/smt-trading/tao/SKILL.md) | End-to-end `TAOUSDT` spot orchestrator |
| [`tao-news-forecaster`](skills/smt-trading/tao/news-forecaster/SKILL.md) | RSS feeds, shock scoring, fundamental vs. liquidation-flush taxonomy |
| [`tao-market-regime-analyst`](skills/smt-trading/tao/market-regime-analyst/SKILL.md) | Adaptive `7d/30d/90d/All` regimes, autocorrelation, UTC sessions, peers |
| [`tao-microstructure-analyst`](skills/smt-trading/tao/microstructure-analyst/SKILL.md) | CKS OFI, bid depth, VPIN, sweep VWAP, CVD, funding/OI/liquidations |
| [`tao-trade-entry-manager`](skills/smt-trading/tao/trade-entry-manager/SKILL.md) | Panic-flush sizing, 5-check falling-knife gate, `5m`/`15m` OB+IFVG (`V1`/`V2`) |
| [`tao-trade-exit-manager`](skills/smt-trading/tao/trade-exit-manager/SKILL.md) | Uncapped trailing (`+0.50%/0.20%`, SL `-0.80%`) & OB+IFVG `1R/2R/3R` scaling |
| [`tao-risk-and-safety-guard`](skills/smt-trading/tao/risk-and-safety-guard/SKILL.md) | Kill-switches, spread/shock pause, API hygiene, paper-first rules |
| [`tao-backtest-and-validator`](skills/smt-trading/tao/backtest-and-validator/SKILL.md) | Zero-look-ahead 1m SL-before-TP audits & OOS crash checks |
| [`tao-data-pipeline-collector`](skills/smt-trading/tao/data-pipeline-collector/SKILL.md) | Free Binance/Subtensor/RSS stack, Taostats v1, `TAOBTC` delist, V508–V602 |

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
