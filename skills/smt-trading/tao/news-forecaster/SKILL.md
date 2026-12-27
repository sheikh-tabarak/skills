---
name: tao-news-forecaster
description: Forecast short-term sentiment and shock risk for Bittensor (TAO/USDT) using free RSS feeds, weighted keyword scoring, Fear & Greed context, and TaoPulse's historical taxonomy separating fundamental crashes from V-bounce liquidation flushes. Use when analyzing TAO news, catalysts, exploits, governance drama, or sharp price drops.
---

# TAO News Forecaster

Scores breaking headlines and determines whether a sudden `TAOUSDT` move is a **buyable liquidation flush** or a **fundamental/security shock to avoid**.

## Authoritative Repo Sources

- RSS fetcher & scorer: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/src/news.ts`
- Verified events DB (96 events): `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/external/chatgpt-audit/TAO_events.csv`
- Flash-crash stress anatomy: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/external/chatgpt-audit/TAO_research_data/stress_summary.csv`
- Reconciled summary: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/tao-reconciled-summary.md`

## 1. Free RSS Feeds & Relevance Tiers

Poll every `5 minutes` (dedupe by lowercased first 70 chars of title):

| Source | URL | Force `TAO` Tag |
| --- | --- | --- |
| GoogleNews-TAO | `https://news.google.com/rss/search?q=Bittensor+OR+%22TAO+crypto%22&hl=en-US&gl=US&ceid=US:en` | Yes |
| BittensorBlog | `https://blog.bittensor.com/feed` | Yes |
| Cointelegraph | `https://cointelegraph.com/rss` | Keyword filter |
| Decrypt | `https://decrypt.co/feed` | Keyword filter |

Relevance weights (48h window, latest 50 items):
- `TAO` (`2.5x`): matches `bittensor|tao|dtao|opentensor|subtensor|subnet|gtao|taostats|v508|v509|v600`
- `AI` (`1.2x`): matches `nvidia|nvda|openai|deepseek|anthropic|ai token|ai crypto|render|fetch|near protocol|decentralized ai|gpu`
- `MACRO` (`0.8x`): matches `bitcoin|btc|fed|fomc|cpi|inflation|tariff|etf|liquidation|crypto market|sec|rate hike|rate cut`

## 2. Headline Sentiment & `SHOCK RISK` Scoring

Score each headline in `[-3, +3]`:
- **Bullish (`+1` each):** `rally, surge, beats, breakout, upgrade, burn, halving, etf, grayscale, listing, listed, institutional, partnership, quantum, revenue, adoption, bullish, soars, jumps, rebound, accumulate, buying, approval, approved, launch, integration, milestone`
- **Bearish (`-1` each):** `crash, plunge, dump, lawsuit, ban, sec charges, liquidation, bearish, sell-off, selloff, drop, drops, falls, vulnerability, scam, rug, outage, warning, ceiling, resistance, bears, fear, downturn, slump, breach`
- **Critical Bearish (`-2` each):** `hack, exploit, halt, stolen, drain, delist, exit`
- Labels: `>= +1` `BULLISH`, `<= -1` `BEARISH`, `0` `NEUTRAL`.
- **Raise `SHOCK RISK = true`** whenever **any** `TAO`-tagged headline in the last 48h scores `<= -2`.

## 3. Critical Historical Rule: Fundamental Shock vs. Liquidation Flush

Verified across `stress_summary.csv` (Binance Spot vs. Perp `5m` stress bars):

| Event Type | Real Examples | Spot Daily Close | Action |
| --- | --- | --- | --- |
| **Non-fundamental liquidation cascade** (BTC/macro dumping too) | `2024-08-05` (`-24.8%` low -> **`+5.14%`** close), `2025-02-03` (`-32.7%` -> **`+13.83%`**), `2025-10-10` (`-59.7%` -> `-16.25%` off wick low) | Violent intraday bounce | Eligible for **Falling-Knife Gate** rebound trade |
| **TAO-specific fundamental / security shock** | `2024-07-02` PyPI exploit & safe-mode (`-12.45%` close), `2026-04-10` Covenant AI exit (`-15.54%` close) | Stays depressed | **STAND DOWN** — do not catch |

Always cross-check:
1. Is **BTC** dumping simultaneously? (Broad market flush = higher rebound odds.)
2. Any `TAO` `SHOCK RISK` headline (`hack/exploit/halt/drain/delist/exit`) or top-subnet departure?
3. Check institutional caveat: Grayscale `GTAO` is an OTC trust (premium/discount swings can be extreme — Dec 2026 saw `+58.4%` premium over NAV).

## 4. Output Format

Return a concise forecast block:
- `48h Weighted Score` (`-3` to `+3`), `TAO` count, `bull / bear` counts
- `SHOCK RISK`: `ON` / `OFF` (cite exact triggering headline if `ON`)
- `Drop Classification`: `LIQ_FLUSH` / `FUNDAMENTAL_SHOCK` / `NO_SHOCK`
- `Macro / F&G Context`: Alternative.me Fear & Greed (`https://api.alternative.me/fng/`) + upcoming CPI/FOMC/earnings catalysts
