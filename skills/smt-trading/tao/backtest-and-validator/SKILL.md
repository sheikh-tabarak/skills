---
name: tao-backtest-and-validator
description: Design, run, and audit zero-look-ahead backtests for Bittensor (TAO/USDT) strategies using real 1m Binance candles, pessimistic intrabar SL-before-TP ordering, out-of-sample crash stress testing, and realistic fee/slippage modeling. Use when verifying or comparing trading strategies.
---

# TAO Backtest & Strategy Validator

Prevents curve-fitting, look-ahead bias, and inflated win rates when testing `TAOUSDT` trading ideas.

## Authoritative Repo Sources

- 12m backtest & validation script: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/validate_12m.mjs`
- Entry × exit matrix script: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/research_entry_exit.mjs`
- 1m statistical analyzer: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/analyze_1m.mjs`
- Stress-test verifier: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/external/chatgpt-audit/TAO_research_data/verify.py`
- Entry/exit research report: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/entry-exit-research.md`

## 1. Mandatory Anti-Bias Checklist

Every backtest MUST satisfy all 6 rules before results are trusted:

1. **Zero look-ahead:** Signals computed strictly from **closed** bars (`t`) — never peek at `t+1` high/low/close.
2. **Pessimistic intrabar ordering:** On any `1m` bar (or higher-TF bar) touching both SL and TP, **assume SL hits FIRST**.
3. **Closed-candle trailing audits:** Re-verify trailing stops on closed prices only (avoid fantasy intrabar-high peeks).
4. **Realistic round-trip fees + slippage:** Test at minimum **`0.15%` RT (BNB)** AND stress-test **`0.20%–0.206%` RT (standard/market)**. Include sweep slippage for order size where L2 book exists.
5. **Strict In-Sample / Out-of-Sample split:** Always keep an unseen crash period (e.g., TaoPulse holds out `2026-12-01` -> `2026-12-25` including the Dec 4 waterfall!).
6. **Minimum sample & monthly consistency:** Check total `n`, monthly hit count (e.g., `10/12` months profitable), profit factor (`PF`), max drawdown (`MaxDD%`), average R-multiple, and worst single loss.

## 2. Reject Red Flags Immediately

- High win rate (`60–71%`) with negative expectancy (`PF < 1.0`) — tiny TP clipped below SL+fees.
- Strategy survives **only** with `NO SL`.
- Edge disappears when waiting for realistic fill price or adding `+0.05%` extra slippage.
- Strategy relies on `1–2` outlier trades for most of its net profit.
- Different engine code between backtest and live execution (always share one pure engine module).

## 3. Existing Verification Commands (in `sheikh-tabarak/TaoPulse`)

```sh
# 1m historical analysis & regime checks
node research/analyze_1m.mjs

# 12-month strict validation
node research/validate_12m.mjs

# Entry x Exit matrix across 561,616 bars
node research/research_entry_exit.mjs

# Rebuild multi-window regime_buckets.json from CSV archives
npm run import:history
```

## 4. Required Report Format

Always report a clean table showing:
`Variant | Window | N | Win% | PF | Avg Net% | Total Net% | MaxDD% | Fee RT% | OOS Result`
followed by a 2–3 bullet honest verdict (`PASS_TO_PAPER` / `NEEDS_FILTER` / `REJECT`).
