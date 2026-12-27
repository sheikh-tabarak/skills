---
name: tao-data-pipeline-collector
description: Build and maintain free, zero-key live and historical data pipelines for Bittensor (TAO/USDT) using Binance Spot/Futures WebSockets & REST, Subtensor public RPC, Alternative.me Fear & Greed, RSS news, and SQLite WAL storage. Includes critical TaoPulse API and tokenomics gotchas. Use when adding feeds, debugging collectors, or interpreting TAO supply/runtime data.
---

# TAO Data Pipeline Collector

Free, production-tested data stack powering [sheikh-tabarak/TaoPulse](https://github.com/sheikh-tabarak/TaoPulse) with **zero paid APIs required**.

## Authoritative Repo Sources

- Binance REST & signed read-only client: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/src/binance.ts`
- Live WebSocket collector: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/src/collector.ts`
- SQLite schema & queries: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/src/db.ts`
- History bulk importer: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/src/import_history.mjs`
- Burn history CSV: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/external/chatgpt-audit/TAO_research_data/burn_history.csv`
- Runtime enactments CSV: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/external/chatgpt-audit/TAO_research_data/runtime.csv`

## 1. Free Live Data Stack

| Stream | Endpoint | Key? | Data |
| --- | --- | --- | --- |
| **Binance Spot WS** | `wss://stream.binance.com:9443/stream?streams=taousdt@kline_1m/btcusdt@kline_1m/taousdt@bookTicker/taousdt@depth20@1000ms/taousdt@aggTrade` | No | 1m candles, top-of-book, L20 depth, trades/CVD |
| **Binance Spot REST** | `https://api.binance.com/api/v3/klines` & `/ticker/24hr` | No | `TAOUSDT`, `BTCUSDT`, `ETHUSDT`, `RENDERUSDT`, `FETUSDT`, `NEARUSDT` |
| **Binance Futures WS** | `wss://fstream.binance.com/ws/!forceOrder@arr` | No | Forced liquidations (`TAOUSDT`, `BTCUSDT >= $50K`) |
| **Binance Futures REST** | `https://fapi.binance.com/fapi/v1/` (`premiumIndex`, `openInterest`, `fundingRate`) | No | Funding, mark/index basis, OI |
| **Subtensor Public WS** | `wss://entrypoint-finney.opentensor.ai:443` | No | On-chain `sudo`, `triumvirate`, `pqKeys`, `ShortDefaulted`, `AddStakeBurn`, `AlphaBurned`, top-6 `subnetTAO` reserves |
| **Fear & Greed** | `https://api.alternative.me/fng/` | No | Sentiment `0–100` (poll 30m) |
| **RSS News** | GoogleNews-TAO, Cointelegraph, Decrypt, BittensorBlog | No | Live headlines (poll 5m) |
| **Optional Upgrade** | `https://api.taostats.io/v1/` | Free key | Exchange labels, lending utilization, deep subnet stats |

## 2. Critical API & Data Gotchas (Verified)

1. **DO NOT poll `TAOBTC`** — Binance delisted spot `TAO/BTC` on **Oct 30, 2026 (`03:00 UTC`)**. Compute synthetic `TAO/BTC = TAOUSDT / BTCUSDT`.
2. **Taostats retired legacy `/api/*` on Nov 9, 2026.** Always use `https://api.taostats.io/v1/...` with header **`Authorization: <KEY>`** (**no `Bearer ` prefix!**).
3. **Binance Seed Tag removed** from TAO on Jul 9, 2025.
4. **Supply & burn accounting rules:**
   - Permanent **burns** cut outstanding supply *without* slowing the `TotalIssuance` halving counter; **recycling** slows the halving counter.
   - Ignore historical **accounting recounts** as fake dumps/burns (`Runtime 146: -943K TAO`, `Runtime 290: +387K TAO`, `Sep 15, 2026: +172K TAO root shortfall fix`).
5. **Key Dec 2026 Bittensor Runtime Milestones:**
   - `2026-12-16` **V508**: Pool Liquidity Tax (`18%`/yr -> `~1,042 TAO/day` 7d avg burn -> `~2,544` net TAO/day vs `3,600` gross) + short-default residual burns.
   - `2026-12-17` **V500**: Post-Quantum consensus (`ML-DSA-44`; recovery cap `4 migrations/block = 28,800/day`).
   - `2026-12-18` **V509/V600**: Credited-flow accounting & size-adjusted ranks.
   - `2026-12-21` **V601**: Locked-alpha collateral + native tx fees to block authors.
   - `2026-12-22` **V602**: Direct redemption of realized root basket beta into free TAO.

## 3. SQLite Storage Conventions

- Always enable `PRAGMA journal_mode = WAL;`, `PRAGMA synchronous = NORMAL;`, and `PRAGMA busy_timeout = 15000;` so concurrent readers/importers don't collide.
- Core tables: `candles` (PK `symbol, timeframe, open_time`), `book_snapshots`, `derivatives_snapshots`, `liquidations`, `sentiment_snapshots`, `market_events`, `burn_history`, `news_articles`, `predictions`, `paper_trades`.
- Keep `data/*.db` and `.env` / `.ENV` gitignored; export CSV snapshots on demand.
- Require **Node.js >= 22.13** (`node:sqlite` + native TypeScript execution — zero `npm install` needed).
