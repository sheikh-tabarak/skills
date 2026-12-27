---
name: tao-risk-and-safety-guard
description: Enforce trading risk limits, kill-switches, shock/event pauses, API key security hygiene, and paper-first validation gates for Bittensor (TAO/USDT). Use before enabling automation, reviewing exchange API settings, tuning position sizing, or auditing strategy safety.
---

# TAO Risk & Safety Guard

Hard guardrails that override every entry signal. If any rule here fails, the decision is **`NO TRADE` / `PAUSED`**.

## Authoritative Repo Sources

- Environment & config defaults: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/src/env.ts`
- Collector safety logic: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/src/collector.ts`
- Stress-event anatomy: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/tao-reconciled-summary.md`

## 1. Hard Trading Kill-Switches

| Guardrail | Default Rule | Why |
| --- | --- | --- |
| **Max Daily Loss** | `-$30.00` (`-3%` of `$1,000`) -> `HALTED` | Stops revenge-trading / regime mismatch bleed |
| **Single Position Only** | Max 1 open trade per bot; never average down blindly | Prevents compounding exposure in waterfalls |
| **Max Position Allocation** | `<= 25%` of equity (never `100%` all-in) | Keeps `>= 75%` buffer in `Free USDT` |
| **Spread Ceiling** | Skip if live spread `> 0.12%` | Liquidity drain protection |
| **Hard Stop-Loss Mandatory** | Never disable SL (`NO SL` dropped `-6.0%` on Dec 4 alone!) | Prevents catastrophic left-tail loss |
| **Slippage Cap** | Skip if `$200` sweep slippage `> 10 bp` | Thin-book protection |

## 2. Pause Windows (Stand Aside or Widen Caution)

- **`SHOCK RISK` news (`TAO` score `<= -2`):** Hacks, exploits, safe-mode halts, delistings, major subnet departures (e.g., Jul 2024 PyPI hack, Apr 2026 Covenant exit).
- **Major US Macro Prints:** CPI, PPI, PCE, NFP (`12:30` / `13:30 UTC`), FOMC rate decisions & Powell speeches.
- **Holiday / Weekend Thin Books:** Late December (`Dec 24 – Jan 2`) and low-volume Sat–Sun windows.
- **Exchange Incidents:** API errors, stale WebSocket ticks (`spotWsConnected = false`), or stablecoin depegs.

## 3. Exchange API & Secret Hygiene

1. Keep `.env` / `.ENV` **gitignored** — never print, log, or commit keys/secrets.
2. On Binance API keys:
   - **Withdrawals:** **OFF**
   - **Internal Transfers:** **OFF**
   - **IP Restriction:** **ON** (whitelist server IP only)
   - **Spot Trading:** **OFF** (read-only) until paper-mode validation passes statistically.
3. Validate exchange rules (`LOT_SIZE 0.0001 TAO`, `MIN_NOTIONAL $5.00`) before order sizing.

## 4. Paper-First Promotion Checklist

Before considering real-money execution:
- Minimum **100+ live paper trades/predictions** logged across varying volatility regimes.
- **Net expectancy > 0** *after* realistic fees (`0.15%–0.206%` taker/BNB) **and** live L20 sweep slippage.
- Drawdown stays comfortably within risk tolerance (`< 10%` max DD).
- All safety flags verified (`halted`, `spreadPct`, `armedKnife` expiry, crash stop-loss).

## 5. Fundamental Warning

Crypto spot trading carries substantial risk of loss. Historical empirical results (even across `1.42M+` candles) do not guarantee future performance.
