---
name: tao-trade-entry-manager
description: Plan and validate spot long entries for Bittensor (TAO/USDT) using TaoPulse's dynamic panic-flush sizing, 5-check falling-knife stabilization gate, Binance LOT_SIZE/MIN_NOTIONAL math, and independent 5m/15m Order Block + IFVG (V1 retest / V2 immediate) setups. Use when deciding whether, when, and how much TAO to buy.
---

# TAO Trade Entry Manager

Produces deterministic, fee-aware **Spot `TAOUSDT` BUY** decisions (or `WAIT in USDT`) across two supported entry engines.

## Authoritative Repo Sources

- Live execution & falling-knife gate: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/src/collector.ts`
- Entry timing research (561K bars): `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/entry-exit-research.md`
- Predictor BUY%/SELL% scoring: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/src/predictor.ts`
- Sweep VWAP helper: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/external/chatgpt-audit/TAO_rebound_lab/signals.ts`

## Engine A — TaoPulse Panic-Flush + Falling-Knife Gate (Verified Primary)

### 1. Pre-Trade Safety Checks (All Required)
- Bot is **flat** (`0.0000 TAO` open, all equity in `Free USDT`)
- Daily loss kill-switch **not tripped** (`Daily PnL > -$30.00` / `-3%` of `$1,000`)
- Live top-of-book spread **`<= 0.12%`**
- No active fundamental/security shock from [`news-forecaster`](../news-forecaster/SKILL.md)

### 2. Dynamic Allocation Table (Checked on Every Closed `1m` Candle)

| Trigger Condition | Allocation (% of Equity) | On `$1,000` |
| --- | ---: | ---: |
| `TAO 1m <= -1.2%` | **`25%`** | `$250` |
| `BUY % >= 68%` & readiness `>= 60` | **`20%`** | `$200` |
| `TAO 1m <= -1.0%` | **`15%`** | `$150` |
| `BTC 1m <= -0.5%` | **`15%`** | `$150` |
| `BUY % 60–67%` & readiness `>= 55` | **`12%`** | `$120` |
| Anything weaker | **`0%` (`WAIT`)** | `$0` |

*Never buy micro-dips (`<= -0.4%`):* 561K-bar study showed US-hours micro-dips (`835` trades/yr) lost **`-32.2%` to `-70.3%`** under every exit rule.

### 3. Falling-Knife Stabilization Gate (`ARMED`, Max `3 min` Window)

Do **not** blindly catch the first `-1.2%` bar, and do **not** wait 60–180s for a full green `1m` candle (waiting a full green bar dropped `15m` rebound edge from `+18.0%` to `+1.0%`!). Use **seconds-level confirmation** — execute `BUY` only once **all 5 pass**:
1. Normalized OFI `>= -0.15`
2. Top-3-tick bid depth `>= $2,000` **and** `>= 55%` of 5m median
3. Live price bounced **`>= +0.06%`** (`+6 bp`) above the local flush low
4. Live spread **`<= 0.12%`**
5. Simulated `sweep('BUY')` slippage for order size **`<= 0.10%`** (`10 bp`)

If not confirmed within **3 minutes**, cancel cleanly (`KNIFE AVOIDED`).

## Engine B — SMC Order Block + IFVG (`5m` & `15m` Independent Bots)

Keep **`5m`** and **`15m`** as completely separate engines, state machines, and wallets:
1. **Detect Bullish OB:** Last bearish candle (`close < open`) before a bullish displacement candle closing above recent swing high (`BOS`, body `>= 1.25x–1.35x` avg body).
2. **Wait for OB Tap:** Subsequent candle enters `[ob.low, ob.high]` without closing below `ob.low`.
3. **Wait for Bullish IFVG:** A recent 3-candle bearish FVG (`c[i-2].low > c[i].high`, height `>= 0.04%–0.06%`) gets invalidated by a candle closing strictly above `fvg.top`.
4. **Two Entry Versions (test independently):**
   - **V1 (Retest):** Wait up to `10–12` bars for price to pull back into `[ifvg.low, ifvg.high]`; cancel if candle closes below `ifvg.low`.
   - **V2 (Immediate):** Enter at the close of the candle that confirms the IFVG.
5. **Risk Bounds:** Skip setups if risk to structural SL (`min(ob.tapLow, ob.low, ifvg.low) * (1 - buffer)`) is `< 0.25%` (fee-crushed) or `> 2.5%` (`5m`) / `3.5%` (`15m`).

**Honest 180d `TAOUSDT` Spot benchmark note (`257,646` 1m bars, `0.15%` RT fee, SL-before-TP):**
- **V1 (Retest) beat V2 (Immediate)** on both timeframes (`5m-V1: 49.2% W, PF 0.64, -14.78%` vs `5m-V2: 46.2% W, -21.89%`; `15m-V1: -9.97%` vs `15m-V2: -12.64%`), **but all 4 raw variants lost money on Spot** after `0.15%` fees and exact-entry BE stops. Run paper-only and filter before trusting live.

## Exact Binance Spot Sizing & Fill Math

- Minimum notional: **`$5.00`** (`MIN_NOTIONAL`)
- Lot step size: **`0.0001 TAO`** (`LOT_SIZE`)
```ts
qty = Math.floor((notionalUsdt / entryPrice) * 10_000) / 10_000;
```
- Estimate realistic fill by walking live L20 ask book (`sweep('BUY', asks, qty).vwap`).
- Never enter unless `qty > 0 && qty * entryPrice >= 5.0`.
