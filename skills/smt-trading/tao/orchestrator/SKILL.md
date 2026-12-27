---
name: smt-trading-tao
description: Master orchestrator for Bittensor (TAO/USDT) spot trading, analysis, prediction, risk control, backtesting, and data collection. Powered by verified research and code from the public sheikh-tabarak/TaoPulse repository. Use whenever working on TAO/USDT strategies, TaoPulse features, or Bittensor market decisions.
---

# SMT Trading — Bittensor (`TAOUSDT`) Orchestrator

End-to-end workflow for **Binance Spot `TAOUSDT`** (long-only), grounded in `1.42M+` real `1m` candles (`2024-04-11` onward), `96+` verified events, `198` runtime enactments, and strict zero-look-ahead backtests from the public [sheikh-tabarak/TaoPulse](https://github.com/sheikh-tabarak/TaoPulse) repo.

## Sub-Skills

| Sub-Skill | When to Load |
| --- | --- |
| [`news-forecaster`](../news-forecaster/SKILL.md) | Scoring RSS headlines, Fear & Greed, or classifying a dump as fundamental shock vs. liquidation flush |
| [`market-regime-analyst`](../market-regime-analyst/SKILL.md) | Choosing `AUTO / 7d / 30d / 90d / All` window, reading BTC/RENDER/ETH/FET/NEAR beta, UTC session timing |
| [`microstructure-analyst`](../microstructure-analyst/SKILL.md) | Reading OFI, bid depth, VPIN, sweep VWAP, CVD, funding, OI, forced liquidations |
| [`trade-entry-manager`](../trade-entry-manager/SKILL.md) | Evaluating buy triggers, position sizing, falling-knife gate, or `5m`/`15m` OB + IFVG (`V1`/`V2`) entries |
| [`trade-exit-manager`](../trade-exit-manager/SKILL.md) | Setting SL, uncapped trailing stop, signal/time exits, or `1R/2R/3R` partial profit targets |
| [`risk-and-safety-guard`](../risk-and-safety-guard/SKILL.md) | Checking daily loss kill-switch, spread ceiling, event/API safety, and paper-mode guardrails |
| [`backtest-and-validator`](../backtest-and-validator/SKILL.md) | Designing or auditing backtests without look-ahead bias or optimistic intrabar fills |
| [`data-pipeline-collector`](../data-pipeline-collector/SKILL.md) | Fetching free live Binance/Subtensor/RSS/FNG data or avoiding known TAO API gotchas |

## End-to-End Decision Sequence

Run these in order for any live `TAOUSDT` trade evaluation:

1. **Safety check** (`risk-and-safety-guard`) — confirm flat/allowed exposure, daily loss limit not hit (`> -3%`), spread `<= 0.12%`, no major CPI/FOMC/exploit window.
2. **Shock check** (`news-forecaster`) — if price dumped, confirm it is **not** a TAO-specific exploit/governance/subnet-exit shock before buying rebounds.
3. **Regime & cross-asset check** (`market-regime-analyst`) — verify active volatility window (`7d/30d/90d/All`), UTC session liquidity, and whether BTC/AI peers are dumping together.
4. **Microstructure confirmation** (`microstructure-analyst`) — verify normalized OFI, top-3-tick bid depth, VPIN toxicity, sweep slippage, and OI drop (long liquidation cascade).
5. **Entry plan** (`trade-entry-manager`) — select exact trigger, allocation `%`, Binance `0.0001 TAO` lot size, and confirmation gate (or `WAIT in USDT`).
6. **Exit plan** (`trade-exit-manager`) — define exact hard stop, trailing/target exit, fee hurdle (`0.15%` BNB RT default), and 100% exit back to `USDT`.

## Canonical Public Data Sources (`sheikh-tabarak/TaoPulse`)

- Reconciled master summary: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/tao-reconciled-summary.md`
- 89-factor taxonomy: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/tao-all-factors.md`
- 561K-bar entry/exit study: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/entry-exit-research.md`
- Verified events CSV (96 rows): `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/external/chatgpt-audit/TAO_events.csv`
- Burn history CSV: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/external/chatgpt-audit/TAO_research_data/burn_history.csv`
- Stress 5m summary CSV: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/external/chatgpt-audit/TAO_research_data/stress_summary.csv`
- Runtime enactments CSV (198 rows): `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/external/chatgpt-audit/TAO_research_data/runtime.csv`
- Core code: `src/predictor.ts`, `src/collector.ts`, `src/news.ts`, `src/binance.ts`, `src/db.ts`, `research/external/chatgpt-audit/TAO_rebound_lab/signals.ts`

## Non-Negotiable Ground Truths

- **Binance `TAOBTC` spot pair was delisted Oct 30, 2026 (`03:00 UTC`).** Always compute synthetic `TAO/BTC = TAOUSDT / BTCUSDT`.
- **Taostats retired legacy `/api/*` on Nov 9, 2026.** Use `https://api.taostats.io/v1/...` with `Authorization: <KEY>` (no `Bearer ` prefix).
- **Binance Spot `TAOUSDT` is long-only.** Current TaoPulse runs read-only account sync + paper trading (no real-money execution).
- **Disclaimer:** Research and simulation guidance only — never guarantee returns.
