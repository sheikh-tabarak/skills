---
name: tao-trade-exit-manager
description: Manage stop-losses, armed trailing stops, signal-reversal exits, time stops, and 1R/2R/3R partial profit-taking for Bittensor (TAO/USDT) spot positions. Grounded in TaoPulse's 561,616-bar entry-exit study proving why uncapped trailing beats tiny fixed take-profits after fees. Use when configuring or auditing trade exits.
---

# TAO Trade Exit Manager

Protects capital from waterfall crashes while letting winning moves clear Binance Spot fees (`0.15%` BNB RT default, `0.20%` standard).

## Authoritative Repo Sources

- 561K-bar exit matrix study: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/entry-exit-research.md`
- Raw matrix JSON: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/entry_exit_matrix.json`
- Live barrier engine: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/src/collector.ts`

## Golden Rule (Proven on `561,616` Real `1m` Bars)

> **Never cap winners smaller than your stop-loss after fees.**

On `TAO 1m <= -1.2%` (`72` trades/yr, `0.15%` BNB RT fee):

| Exit Rule | Win Rate | Avg Net / Trade | 12m Total | PF | Dec OOS |
| --- | ---: | ---: | ---: | ---: | ---: |
| TP `+0.25%` / SL `-0.60%` | `70.8%` | **`-0.148%`** | **`-10.2%`** | `0.32` | `-0.4%` |
| TP `+0.35%` / SL `-0.60%` | `63.9%` | **`-0.134%`** | **`-9.3%`** | `0.49` | `0.0%` |
| TP `+0.80%` / SL `-0.50%` | `51.4%` | `+0.029%` | `+2.0%` | `1.10` | `+0.4%` |
| **Trail `+0.50% / 0.20%` · SL `-0.80%`** | **`54.2%`** | **`+0.097%`** | **`+6.7%`** | **`1.27`** | **`-0.4%`** |
| **Hold `15m` · Catastrophe SL `-1.50%`** | **`62.5%`** | **`+0.242%`** | **`+18.0%`** | **`1.50`** | `-1.1%` |
| Hold `15m` · **NO SL** | `66.7%` | `+0.353%` | `+27.6%` | `1.78` | **`-6.0%`** *(avoid!)* |

Why tiny TP fails: with `TP +0.35% / SL -0.60%`, one loss (`-0.75%` net) erases **3.75 wins** (`+0.20%` net).

## Exit System A — TaoPulse Uncapped Trailing Stack (Checked Every Live Tick)

Exit **100% of exact `qty_tao` bought** back to `USDT` on the first condition hit (priced via live L20 bid `sweep('SELL')` VWAP):

| Priority | Rule | Default |
| ---: | --- | --- |
| 1 | **Hard Stop Loss** | Gross PnL `<= -0.80%` |
| 2 | **Fixed TP Ceiling** | `0%` (uncapped; only fires if user explicitly sets `> 0` and net `> 0`) |
| 3 | **Armed Trailing Stop** | Arms at **`+0.50%`** gross -> exits on **`0.20%`** giveback from peak (only when net `> 0`) |
| 4 | **Signal Reversal Exit** | `SELL % >= 72%` after holding `>= 2 min` and net `> +0.03%` |
| 5 | **Time Stop** | Exit at **`15 minutes`** |

## Exit System B — OB + IFVG 3-Target R:R Scaling

Given `risk = entryPrice - initialStopPrice` (`1R`):

| Level | Price | Action |
| --- | --- | --- |
| **SL** | `initialStopPrice` | Close `100%` remaining |
| **TP1 (`1R`)** | `entryPrice + 1 * risk` | Sell **`50%`** of initial qty + move SL to **`entryPrice`** (`RISK_FREE_1R`; optionally `entry * (1 + feeRtPct)` for fee-adjusted BE) |
| **TP2 (`2R`)** | `entryPrice + 2 * risk` | Sell **`25%`** of initial qty |
| **TP3 (`3R`)** | `entryPrice + 3 * risk` | Sell remaining **`25%`** |

### Spot Dust Handling
- Round every partial sell down to `0.0001 TAO`.
- If the remaining balance after a partial sell would be `< $5.00` (`MIN_NOTIONAL`), roll it into the current exit so zero unsellable dust stays stuck.

## Fee Hurdle & Break-Even Formula

- Default BNB round-trip fee: **`0.15%`** (`0.075%` buy + `0.075%` sell)
- Standard fee: **`0.20%`** (`0.10%` buy + `0.10%` sell)
- Break-even price: `entryPrice * (1 + feeRtPct / 100)`
- Always report both **gross `%`** and **net `%` / `$` after fees**.
