---
name: tao-microstructure-analyst
description: Analyze real-time order-book microstructure, liquidity, order flow, and futures derivatives positioning for Bittensor (TAO/USDT). Covers CKS normalized OFI, top-3-tick bid depth, VPIN toxicity, sweep VWAP slippage, L5/L20 imbalance, CVD, funding rate, open interest delta, and forced liquidations. Use before confirming entries or diagnosing flash flushes.
---

# TAO Microstructure & Derivatives Analyst

Separates **recoverable absorption / flush exhaustion** from **toxic waterfalls** using live Binance Spot L2 + trades + Futures data.

## Authoritative Repo Sources

- Signal math implementation: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/external/chatgpt-audit/TAO_rebound_lab/signals.ts`
- Rebound lab notes: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/external/chatgpt-audit/TAO_rebound_lab/README.md`
- Collector integration: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/src/collector.ts`
- Factor taxonomy (Sections 1 & 3): `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/tao-all-factors.md`

## 1. Core Spot Microstructure Signals

| Metric | Source Stream | Healthy / Rebound Read | Danger / Waterfall Read |
| --- | --- | --- | --- |
| **Spread (`top-of-book`)** | `taousdt@bookTicker` | `<= 0.12%` (tick `$0.10`, ~`0.056%` at `$179`) | `> 0.12%` (liquidity vanishing) |
| **Normalized OFI** (Cont-Kukanov-Stoikov) | `taousdt@bookTicker` (rolling 60 tops) | `>= -0.15` and rising toward `> 0` | Deeply negative (`< -0.15`) |
| **Top-3-Tick Bid Depth** | `taousdt@depth20@1000ms` | `>= $2,000` **and** `>= 55%` of 5m median | Bids pulled / `< $2,000` or `< 55%` med |
| **Sweep Slippage (`$200`)** | `taousdt@depth20@1000ms` (`sweep()`) | `<= 10 bp` (`0.10%`) | `> 10 bp` (thin ask/bid book) |
| **VPIN Toxicity** | `taousdt@aggTrade` (last 400 prints, 10 buckets) | Low/normal balanced flow | Extreme one-sided informed selling |
| **L5 / L20 Imbalance** | `taousdt@depth20@1000ms` | Positive or stabilizing | Heavy ask stacking |
| **CVD (`1m`) & Taker Buy %** | `taousdt@aggTrade` / `kline_1m` | Price flat/bouncing + CVD rising (**absorption**) | Aggressive market sells breaking every tick |

## 2. Derivatives & Forced Liquidation Context

Binance Futures dominates TAO perp volume (`~5.7x` Binance Spot turnover):

| Signal | Interpretation |
| --- | --- |
| `Price ↓` + `OI ↓` + `LONG_LIQ` spike (`!forceOrder@arr`) | **Forced long liquidation cascade** — classic prime flush-bounce condition (once news shock is ruled out). |
| `Price ↓` + `OI ↑` | **Fresh shorts piling in** — trend continuation risk; do not blindly catch first bar. |
| `Funding Rate` persistently `>> +0.02%` | Overheated longs — long-flush risk elevated. |
| `Funding Rate < 0` | Crowded shorts — fuel for squeeze/rebound. |
| `Basis (Mark/Index - Spot)` deeply negative | Forced perp selling pulling spot down (temporary dislocation when healthy). |

## 3. Cross-Exchange Depth Note

Spot liquidity is fragmented (Dec 2026 snapshot: KuCoin USDT `$14.8M`, Binance USDT `$11.9M`, Coinbase USD `$5.8M` with deeper `2%` bid book `$697K` vs Binance `$405K`). Watch for Binance-only wicks vs. multi-exchange spot selling.

## 4. Verification Checklist Before Passing to Entry Manager

Return a pass/fail summary for the **5 live execution checks**:
1. `Spread <= 0.12%`
2. `Normalized OFI >= -0.15`
3. `Top-3-tick bid depth >= $2,000 AND >= 55% of 5m median`
4. `Sweep slippage <= 10 bp`
5. `No severe TAO-only OI buildup + CVD collapse`

If any critical check fails, advise **`HOLD / WAIT`** rather than entering into thin air.
