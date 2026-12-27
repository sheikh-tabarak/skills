---
name: tao-market-regime-analyst
description: Analyze Bittensor (TAO/USDT) market regime, adaptive historical window selection (7d/30d/90d/All), volatility drift, 1m autocorrelation, UTC session timing, and cross-asset correlations (BTC, ETH, RENDER, FET, NEAR). Use when deciding whether market conditions favor mean reversion, caution, or standing aside.
---

# TAO Market Regime Analyst

Determines **which historical baseline matches right now** and whether session liquidity and cross-asset beta support trading `TAOUSDT`.

## Authoritative Repo Sources

- Adaptive predictor: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/src/predictor.ts`
- Reconciled correlations & summary: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/tao-reconciled-summary.md`
- 89-factor taxonomy (Sections 2, 8, 9, 11): `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/tao-all-factors.md`
- Correlations CSV: `https://raw.githubusercontent.com/sheikh-tabarak/TaoPulse/main/research/external/chatgpt-audit/TAO_research_data/correlations.csv`

## 1. Multi-Window Adaptive Regime Switching (`AUTO / d7 / d30 / d90 / all`)

Compare recent `1m` range volatility and `1m` lag-1 autocorrelation against the full **Apr 2024 – Dec 2026 (`1.42M+` bars)** baseline:
- **Volatility drift:** Quiet regimes (e.g., late Dec 2026 ran `-28%` to `-40%` quieter than lifetime average) shift probability baselines toward `d7` / `d30` so the bot stops over-expecting big moves that cannot clear `0.15%` RT fees.
- **Autocorrelation check:** TAO empirically exhibits strong **negative `1m–5m` autocorrelation (`t = -19.7` across 525,600 bars)** — short-term mean reversion dominates during panic flushes. If recent autocorrelation flips positive (trending/waterfall), down-weight mean-reversion entries.
- **Rare-bucket fallback:** For extreme flushes (`<= -1.0%` / `<= -1.2%`), fall back to `d90` / `all` whenever `d7` / `d30` lack sufficient sample count (`n`).

Return-bucket definitions (`classifyReturnBucket`):
- `drop_extreme`: `<= -1.0%`
- `drop_hard`: `(-1.0%, -0.5%]`
- `drop_mid`: `(-0.5%, -0.2%]`
- `drop_small`: `(-0.2%, -0.05%]`
- `flat`: `(-0.05%, +0.05%)`
- `up_small`: `[+0.05%, +0.2%)`
- `up_mid`: `[+0.2%, +0.5%)`
- `up_hard`: `[+0.5%, +1.0%)`
- `up_extreme`: `>= +1.0%`

## 2. Verified Cross-Asset Correlations

| Peer | Daily `r` (Apr 2024–Dec 2026, `n=988`) | Daily `r` (Last 90d) | 1m `r` (12m `n=525,600`) |
| --- | --- | --- | --- |
| `RENDERUSDT` | `0.716` (`n=882`) | `0.780` | live collect |
| `ETHUSDT` | `0.659` | `0.784` | live collect |
| `BTCUSDT` | `0.644` | `0.697` | **`0.598`** (`t = 540`) |
| `FETUSDT` | `0.631` | `0.764` | live collect |
| `NEARUSDT` | `0.608` | `0.659` | live collect |

- **Synthetic `TAO/BTC`**: Always compute `TAOUSDT / BTCUSDT` (`TAOBTC` spot pair was delisted Oct 30, 2026).
- **Relative strength:** Rising `TAO/BTC` + AI basket green = TAO-specific inflow. TAO falling while `RENDER/FET/NEAR` are flat/green = check [`news-forecaster`](../news-forecaster/SKILL.md) for a TAO-only shock!

## 3. Verified Session & Calendar Effects (UTC)

- **Peak liquidity / volatility:** `13:00–16:00 UTC` (US overlap) delivers **`~1.8x` 1m volatility** and **`~2.3x` volume** compared to `04:00–10:00 UTC`.
- **Day of week:** Mon–Fri average `1m` range `0.139%–0.153%` vs. Sat–Sun `0.114%–0.116%` (thinner weekend books create sharper flash wicks).
- **Funding resets:** Watch `00:00`, `08:00`, and `16:00 UTC` for micro basis resets.
- **Holiday thin books:** Late Dec (`Dec 24 – Jan 2`) exaggerates both sweeps and `-1.5%` flushes.
- **Macro event windows:** Flag US CPI/PPI/PCE/NFP (`12:30` / `13:30 UTC`) and FOMC releases — naive micro bots get wicked out.

## 4. Output Format

Report:
- `Active Window` (`d7/d30/d90/all`) & reason (volatility drift `%`, autocorr shift)
- `Session Quality` (`PEAK_US` / `NORMAL` / `QUIET_DEAD_TAPE` / `WEEKEND_THIN`)
- `Cross-Asset Sync`: `BTC 1m`, `AI Basket (RENDER/FET/NEAR) 24h`, synthetic `TAO/BTC`
- `Regime Verdict`: `MEAN_REVERTING_OK` / `FEE_TRAP_WAIT` / `WATERFALL_CAUTION`
