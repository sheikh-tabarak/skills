---
name: smt-trading
description: Multi-skill quantitative and smart-money trading framework orchestrator. Use when the user asks to analyze a market, forecast news impact, inspect order-book microstructure, plan trade entries or exits, enforce risk controls, validate/backtest strategies, or build live market data pipelines under the SMT Trading suite.
---

# SMT Trading (Multi-Skill Suite)

Modular trading skill suite organized by asset and domain. Each sub-skill is standalone and can be loaded independently via progressive disclosure, or orchestrated together end-to-end.

## Suite Layout

- [`tao/`](./tao/SKILL.md) — **Bittensor (`TAO/USDT`)** spot analytics, adaptive regime prediction, panic-flush + falling-knife execution, SMC OB/IFVG bots, and verified free data stack backed by the public [TaoPulse](https://github.com/sheikh-tabarak/TaoPulse) repository.
  - [`tao/news-forecaster/`](./tao/news-forecaster/SKILL.md) — Live RSS feeds, headline shock scoring, fundamental vs. liquidation-flush classification.
  - [`tao/market-regime-analyst/`](./tao/market-regime-analyst/SKILL.md) — Multi-window regime detection (`7d/30d/90d/All`), autocorrelation, UTC sessions, peer correlations.
  - [`tao/microstructure-analyst/`](./tao/microstructure-analyst/SKILL.md) — CKS OFI, top-3-tick depth, VPIN toxicity, sweep VWAP slippage, CVD, funding/OI/liquidations.
  - [`tao/trade-entry-manager/`](./tao/trade-entry-manager/SKILL.md) — Dynamic sizing, panic-flush triggers, 5-check falling-knife gate, and `5m`/`15m` OB + IFVG (`V1` retest / `V2` immediate) entries.
  - [`tao/trade-exit-manager/`](./tao/trade-exit-manager/SKILL.md) — Uncapped trailing stop (`+0.50%/0.20%`, `-0.80%` SL), signal-reversal/time stops, and OB+IFVG 3-target `1R/2R/3R` scaling.
  - [`tao/risk-and-safety-guard/`](./tao/risk-and-safety-guard/SKILL.md) — Kill-switches, spread/shock pauses, API key hygiene, and paper-first safeguards.
  - [`tao/backtest-and-validator/`](./tao/backtest-and-validator/SKILL.md) — Zero-look-ahead 1m intrabar SL-before-TP protocol, OOS crash audits, fee realism.
  - [`tao/data-pipeline-collector/`](./tao/data-pipeline-collector/SKILL.md) — Free WS/REST/on-chain collectors, API gotchas, SQLite schema.

## Routing Rules

1. Identify the asset (`TAO` / `TAOUSDT` -> route into [`tao/SKILL.md`](./tao/SKILL.md)).
2. Load **only** the sub-skills required for the current task (do not load all 8 unless performing a full end-to-end trade workflow or system build).
3. Before recommending any live entry, always pass checks from:
   1. `risk-and-safety-guard` (kill-switches, spread, shock risk)
   2. `news-forecaster` (fundamental shock vs. liquidation cascade)
   3. `trade-entry-manager` + `trade-exit-manager` (explicit sizing, stop-loss, fee-covered exit, and exact lot rounding)
4. Default to **paper / simulation mode**. Never advise disabling stop-losses, going all-in, or enabling exchange withdrawals.

## Extending to New Assets

To add another asset (e.g., `btc/`, `sol/`, `xauusd/`), mirror the `tao/` subfolder layout with its own `SKILL.md` orchestrator and specialized sub-skills backed by verified asset-specific data and backtests.
