# Globar AI Trading Engine

> A Windows-native Python automated trading system that researches 20 years of multi-timeframe market data, classifies institutional Supply & Demand zones and Liquidity Sweeps, scores setups with machine learning, executes through one Master MetaTrader 5 (MT5) account, mirrors trades to up to 200 follower accounts, and publishes real-time trade explanations to the Globar platform.

**Primary asset:** `XAU/USD` (Gold). Additional forex pairs are supported through a symbol registry.

> **Workspace note:** This document is intentionally kept separate from the existing chat backend `README.md` so that the Globar AI Intel Core backend remains unchanged. The folder tree in this document describes the standalone trading-engine repository layout. If the trading engine is placed in its own repository, rename this file to `README.md` at that repository root.

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Two-Pipeline Architecture](#2-two-pipeline-architecture)
- [3. Data Storage and Multi-Timeframe Requirements](#3-data-storage-and-multi-timeframe-requirements)
- [4. Supply and Demand Zone Classification](#4-supply-and-demand-zone-classification)
- [5. Liquidity Sweep and Entry Logic](#5-liquidity-sweep-and-entry-logic)
- [6. AI Trade Scorer](#6-ai-trade-scorer)
- [7. Globar Integration and LLM News and Narrator Module](#7-globar-integration-and-llm-news-and-narrator-module)
- [8. Master-to-Follower Trade Mirroring (1 to 200 Accounts)](#8-master-to-follower-trade-mirroring-1-to-200-accounts)
- [9. Repository Structure](#9-repository-structure)
- [10. Installation and Configuration](#10-installation-and-configuration)
- [11. CLI Usage](#11-cli-usage)
- [12. Live Operations (24/5)](#12-live-operations-245)
- [13. Testing, Backtesting, and Go-Live Checklist](#13-testing-backtesting-and-go-live-checklist)
- [14. Security and Risk Controls](#14-security-and-risk-controls)
- [15. Troubleshooting](#15-troubleshooting)

---

## 1. Project Overview

The **Globar AI Trading Engine** separates expensive historical research from latency-sensitive live trading. Research runs offline and produces deterministic Parquet datasets, zone catalogs, backtest reports, and trained model artifacts. A separate live engine runs 24/5 on Windows, connected to one Master MT5 terminal, and reacts only to confirmed market events.

### Core Capabilities

| Capability | Implementation |
|---|---|
| Historical research | 20 years of OHLCV data across 8 timeframes, stored as Apache Parquet |
| Market structure research | Supply & Demand zones, Fair Value Gaps (FVGs), Break of Structure (BOS), and Liquidity Sweeps |
| Zone prioritization | Two-tier classification: **Major** institutional zones vs **Weaker** intraday/secondary zones |
| AI scoring | XGBoost or LightGBM model producing a calibrated `0-100%` win-probability score |
| News protection | Synchronous Globar news gate that pauses entries around high-impact events |
| Execution | One Master MT5 account on a Windows host, running 24/5 |
| Trade replication | Idempotent fan-out from 1 Master account to up to 200 follower accounts |
| Globar integration | Supabase writes, messaging-feed alerts, webhooks, and LLM-generated trade explanations |
| Operations | Paper, demo, and live modes; reconciliation; heartbeats; structured audit logs |

### Supported Markets

| Market | Status | Notes |
|---|---|---|
| `XAU/USD` | Primary | Broker symbols such as `XAUUSD`, `XAUUSD.a`, or `XAUUSDm` are resolved from configuration |
| Major forex pairs | Supported | Examples: `EURUSD`, `GBPUSD`, `USDJPY`, `AUDUSD`, `USDCAD`, `USDCHF`, `NZDUSD` |
| Crosses and metals | Configurable | Add symbol metadata and per-symbol risk limits before enabling live execution |

Every symbol must define its MT5 symbol name, point/pip size, tick value, contract size, volume limits, trading sessions, and broker timezone offset. Gold-specific assumptions must not be hardcoded outside configuration.

### Design Principles

1. **Research and execution are isolated.** Offline jobs never place orders. The live engine never mutates historical training data.
2. **Parquet is the market-data format.** Raw, resampled, zone, feature, and backtest datasets use `.parquet` files, not CSV.
3. **Closed candles only.** Live decisions are made after the relevant candle closes. Forming bars are never treated as confirmed structure.
4. **No look-ahead or repainting.** A zone, sweep, MSS, or FVG is available to a strategy only after the candle that confirms it has closed.
5. **Hard risk controls override AI.** News locks, spread limits, exposure caps, and stale-data checks cannot be overridden by a high ML score or LLM output.
6. **Fail closed.** If the model, news feed, MT5 connection, or follower bridge is unhealthy, new entries are blocked until the system is healthy again.
7. **Idempotent execution and mirroring.** Every order and follower copy has a deterministic key so retries do not duplicate positions.
8. **Progressive rollout.** Validate on historical data, then paper mode, then demo accounts, then a small follower cohort before scaling toward 200 accounts.

---

## 2. Two-Pipeline Architecture

The system is split into two independent pipelines with explicit data contracts between them.

### 2.1 High-Level Architecture

```text
+--------------------------------------------------------------------------------------+
|                    PIPELINE A: OFFLINE RESEARCH & ZONE EXTRACTION                    |
|                                                                                      |
|  MT5 / broker history                                                               |
|  (M5, 20 years)                                                                     |
|        |                                                                             |
|        v                                                                             |
|  +------------------+     +----------------------+     +--------------------------+  |
|  | Pull + validate  | --> | Parquet data lake    | --> | Resample M5 -> M15, M30, |  |
|  | M5 OHLCV         |     | data/raw, processed  |     | 1H, 4H, D1, W1, MN1      |  |
|  +------------------+     +----------------------+     +------------+-------------+  |
|                                                                     |                |
|                                                                     v                |
|  +------------------+     +----------------------+     +--------------------------+  |
|  | XGBoost/LightGBM | <-- | Features + labels    | <-- | Zone extraction + tier   |  |
|  | scorer artifacts |     | setup event replay   |     | classification           |  |
|  +--------+---------+     +----------------------+     +------------+-------------+  |
|           |                                                           |                |
|           | model + feature schema                     Major/Weaker zones .parquet   |
+-----------|-----------------------------------------------------------|----------------+
            |                                                           |
-----------|-----------------------------------------------------------|----------------+
|           v                    PIPELINE B: LIVE EXECUTION ENGINE      v                |
|  +------------------+     +----------------------+     +--------------------------+  |
|  | Closed M5 bars   | --> | Live MTF aggregation | --> | Zone + Liquidity Sweep   |  |
|  | from Master MT5  |     | M15 ... MN1          |     | + MSS + FVG detection    |  |
|  +------------------+     +----------------------+     +------------+-------------+  |
|                                                                     |                |
|                                                                     v                |
|  +------------------+     +----------------------+     +--------------------------+  |
|  | Globar news feed | --> | Synchronous news     | --> | ML Trade Scorer          |  |
|  | via Supabase/API |     | gate + risk checks   |     | calibrated 0-100 score   |  |
|  +------------------+     +----------+-----------+     +------------+-------------+  |
|                                       |                              |                |
|                                       +--------------+---------------+                |
|                                                      |                                |
|                                                      v                                |
|                                         +--------------------------+                  |
|                                         | Master MT5 execution     |                  |
|                                         | one master account       |                  |
|                                         +------------+-------------+                  |
|                                                      |                                |
|                              +-----------------------+------------------------+       |
|                              |                                                |       |
|                              v                                                v       |
|                 +--------------------------+                   +---------------------+ |
|                 | Copy/Allocation Engine   |                   | LLM Narrator        | |
|                 | 1 Master -> 200 followers|                   | plain-English alert | |
|                 +------------+-------------+                   +----------+----------+ |
|                              |                                            |            |
|                              v                                            v            |
|                 +--------------------------+                   +---------------------+ |
|                 | 200 follower MT5 accounts|                   | Globar messaging    | |
|                 | broker copy / MT5 pool   |                   | via Supabase/webhook| |
|                 +------------+-------------+                   +----------+----------+ |
|                              |                                            |            |
|                              +---------------------+----------------------+            |
|                                                    |                                 |
|                                                    v                                 |
|                                      +--------------------------+                    |
|                                      | Supabase audit, alerts,  |                    |
|                                      | trade events, heartbeats |                    |
|                                      +--------------------------+                    |
+--------------------------------------------------------------------------------------+
```

### 2.2 Pipeline A (Offline Research & Zone Extraction)

Pipeline A runs on schedule or on demand. It can run on a workstation, research server, or the same Windows host outside live trading hours.

**Inputs**

- M5 OHLCV history for the configured symbols and 20-year lookback.
- ATR and market-structure parameters from `config.py`.
- Optional point-in-time macroeconomic/news history for backtest realism.

**Stages**

1. **Pull and validate M5 history.** Fetch M5 bars from MT5 in bounded chunks, normalize timestamps to UTC, validate OHLC invariants, deduplicate, and write partitioned `.parquet` files.
2. **Build all timeframes.** Resample M5 into `M15`, `M30`, `1H`, `4H`, `Daily (D1)`, `Weekly (W1)`, and `Monthly (MN1)`. Store each timeframe in Parquet with a consistent OHLCV schema.
3. **Extract Supply & Demand zones.** Scan every timeframe for tight bases, displacement, FVGs, and BOS events. Track zone lifecycle and classify each zone as Major or Weaker.
4. **Detect liquidity events.** Identify swing/session/equal-high-low sweeps, reclaims, MSS confirmations, and FVG entry zones on lower timeframes.
5. **Build the setup dataset.** Replay history chronologically, emit one row per candidate setup at the decision timestamp, and attach only features observable at or before that timestamp.
6. **Backtest and label outcomes.** Simulate entries, stops, targets, spread, commission, slippage, swap, and news locks. Label trades with win/loss or realized R multiple.
7. **Train and calibrate the scorer.** Train XGBoost or LightGBM on walk-forward splits, calibrate probabilities, and persist the model, calibrator, feature schema, and metadata.
8. **Publish artifacts.** Write zone catalogs to `data/zones/` and model artifacts to `models/`. Pipeline B reads only versioned, validated artifacts.

**Outputs**

| Artifact | Location | Consumer |
|---|---|---|
| Normalized M5 OHLCV | `data/processed/<SYMBOL>/M5/` | Resampler, zone extractor, backtester |
| Resampled OHLCV (7 higher timeframes) | `data/processed/<SYMBOL>/<TF>/` | Zone extractor, features, backtester, live engine |
| Major and Weaker zone catalogs | `data/zones/<SYMBOL>/` | Live zone monitor, feature builder |
| Setup features and labels | `data/features/<SYMBOL>/` | Model training/evaluation |
| Trained scorer + calibrator | `models/` | Live scorer |
| Backtest reports and manifests | `outputs/backtests/` | Research review and release gating |

### 2.3 Pipeline B (Live Execution Engine)

Pipeline B runs 24/5 on a Windows host with one logged-in Master MT5 terminal. The live engine processes closed candles, evaluates saved zones, scores eligible setups, applies hard risk/news gates, executes on the Master account, and coordinates follower mirroring.

**Live Loop**

```text
Wait for closed M5 candle
          |
          v
Fetch recent closed M5 bars from Master MT5
          |
          v
Update closed M15, M30, 1H, 4H, D1, W1, MN1 aggregates
          |
          v
Refresh active zones and zone lifecycle from versioned Parquet catalog
          |
          v
Is price at a Major Supply/Demand zone?
          | no                               | yes
          v                                  v
Wait for next M5 close            Detect M15/M5 Liquidity Sweep
                                             |
                                             v
                                    Confirm MSS + FVG
                                             |
                                             v
                                    Compute ML score (0-100%)
                                             |
                                             v
                                    Check Globar news lock + spread + risk
                                             |
                                  +----------+----------+
                                  | blocked             | eligible
                                  v                     v
                         Log reason + alert     Execute on Master MT5
                                                        |
                                                        v
                                               Mirror to follower accounts
                                                        |
                                                        v
                                               Narrate + publish to Globar
```

**Live responsibilities**

- Maintain a single-writer connection to the Master MT5 terminal.
- Keep the local Parquet cache, live candle state, and timeframe aggregators synchronized.
- Watch active zones and detect Liquidity Sweeps, MSS, and FVG confirmations on lower timeframes.
- Score setups with the versioned model and reject stale or mismatched feature schemas.
- Query Globar's news module before any entry and enforce blackout windows.
- Apply deterministic risk rules, lot sizing, and broker constraints before order submission.
- Execute on the Master account and create an idempotent fan-out plan for follower accounts.
- Publish trade events, alerts, and plain-English explanations to Globar/Supabase.
- Monitor open positions, reconcile follower state, and expose health metrics and a kill switch.

### 2.4 End-to-End Trade Lifecycle

| Stage | Actor | Primary Input | Primary Output | Failure Behavior |
|---|---|---|---|---|
| 1. Context | Live zone monitor | Closed M5/M15 + active zones | Active Major zone or no setup | Wait |
| 2. Trigger | Sweep detector | Swing/session liquidity pools | Sweep event with reclaim | Reject candidate |
| 3. Confirmation | Setup engine | M15/M5 structure | MSS + FVG confirmation | Reject candidate |
| 4. Assessment | ML scorer | Multi-timeframe feature vector | Calibrated score `0-100%` | Block if model unhealthy |
| 5. Gate | News gate + risk manager | Globar news, spread, exposure | Allow or block with reason | Fail closed |
| 6. Master execution | MT5 executor | Approved trade plan | Filled/partial/rejected order | Retry safely or abort |
| 7. Fan-out | Copy engine | Master fill event | Per-follower executions | Track, retry, reconcile, alert |
| 8. Narration | LLM narrator | Structured trade context | Plain-English explanation | Use deterministic template |
| 9. Monitoring | Position manager | Live prices + open positions | Modifications/closes/alerts | Reconnect, reconcile, escalate |

---

## 3. Data Storage and Multi-Timeframe Requirements

### 3.1 Apache Parquet Only

All market-data artifacts **must** be stored as **Apache Parquet (`.parquet`)**. CSV is not permitted for OHLCV history, resampled timeframes, zones, features, labels, or live bar caches.

Why Parquet on Windows:

- Columnar reads let the engine load only the columns needed for a timeframe or feature set.
- Snappy/Zstd compression reduces disk usage for 20 years of M5 data.
- Pandas, Polars, and PyArrow read Parquet efficiently with predictable memory usage.
- Typed schemas preserve UTC timestamps, numeric precision, and dictionary-encoded symbols without CSV type inference.
- Partitioning by symbol, timeframe, and year makes incremental updates and point-in-time reads fast.

### 3.2 Required Timeframes

The engine supports all **8 timeframes** over a **20-year historical span**:

| Repository Label | MT5 Constant | Duration | Primary Role | Source |
|---|---|---:|---|---|
| `M5` | `mt5.TIMEFRAME_M5` | 5 minutes | Live trigger granularity, lower-timeframe sweep/FVG confirmation | Pulled directly from MT5 |
| `M15` | `mt5.TIMEFRAME_M15` | 15 minutes | Lower-timeframe sweep and MSS confirmation, Weaker zones | Resampled from M5 |
| `M30` | `mt5.TIMEFRAME_M30` | 30 minutes | Intraday structure, Weaker zones | Resampled from M5 |
| `1H` | `mt5.TIMEFRAME_H1` | 1 hour | Intraday trend and secondary reaction zones | Resampled from M5 |
| `4H` | `mt5.TIMEFRAME_H4` | 4 hours | Major zone detection and higher-timeframe bias | Resampled from M5 |
| `Daily (D1)` | `mt5.TIMEFRAME_D1` | 1 day | Major zone detection, swing bias, liquidity pools | Resampled from M5 |
| `Weekly (W1)` | `mt5.TIMEFRAME_W1` | 1 week | Institutional context and Major zones | Resampled from M5 |
| `Monthly (MN1)` | `mt5.TIMEFRAME_MN1` | 1 month | Macro context and highest-priority zones | Resampled from M5 |

MT5 uses the names `H1` and `H4`; this project uses the user-facing labels `1H` and `4H` consistently across directories, zone records, logs, and CLI arguments.

### 3.3 Parquet Layout

```text
data/
|-- raw/
|   `-- XAUUSD/
|       `-- M5/
|           |-- year=2006/part-00000.parquet
|           |-- year=2007/part-00000.parquet
|           `-- year=2026/part-00000.parquet
|-- processed/
|   `-- XAUUSD/
|       |-- M5/year=.../part-00000.parquet
|       |-- M15/year=.../part-00000.parquet
|       |-- M30/year=.../part-00000.parquet
|       |-- 1H/year=.../part-00000.parquet
|       |-- 4H/year=.../part-00000.parquet
|       |-- D1/year=.../part-00000.parquet
|       |-- W1/year=.../part-00000.parquet
|       `-- MN1/year=.../part-00000.parquet
|-- zones/
|   `-- XAUUSD/
|       |-- major/year=2026/zones.parquet
|       `-- weaker/year=2026/zones.parquet
`-- features/
    `-- XAUUSD/
        `-- setups/year=2026/part-00000.parquet
```

Each Parquet file is self-describing, sorted by `bar_open_utc`, deduplicated, and accompanied by a manifest containing row counts, minimum/maximum timestamps, schema version, and source generation timestamp.

### 3.4 Pulling M5 from MT5

Pipeline A pulls M5 history from MT5 as the canonical base series and derives every higher timeframe from it.

1. **Resolve the broker symbol.** Call `mt5.symbols_get()` and select the configured symbol (including broker suffixes such as `.a`, `.m`, or `m`). Fail loudly if the symbol is unavailable.
2. **Verify symbol specifications.** Read `symbol_info()` for point size, digits, tick size, contract size, minimum/step/max volume, stop level, and trade mode.
3. **Define the 20-year window.** Calculate `start_utc` and `end_utc` or accept explicit `--start` and `--end` arguments. The live engine records actual data coverage rather than assuming the broker supplied the full range.
4. **Request in chunks.** Use `mt5.copy_rates_range(symbol, mt5.TIMEFRAME_M5, start, end)` in bounded chunks (for example, 30-90 days per request) so large history downloads do not exceed terminal or broker limits.
5. **Normalize the schema.** Convert MT5 epoch timestamps to UTC `bar_open_utc`; retain `open`, `high`, `low`, `close`, `tick_volume`, `spread`, and `real_volume` where available. Cast OHLC to `float64`, volumes to `int64`, and spread to `float32`.
6. **Validate and deduplicate.** Sort by `bar_open_utc`, drop duplicate timestamps keeping the latest corrected bar, enforce `high >= max(open, close)` and `low <= min(open, close)`, and reject negative or zero invalid prices.
7. **Write Parquet.** Partition raw M5 by year using Polars or PyArrow and write `.parquet` files atomically through a temporary file and rename.
8. **Check coverage.** Record requested range, actual range, missing sessions, weekend gaps, and holiday gaps. If the broker does not provide 20 years of M5 history, report the exact shortfall; never fabricate bars by forward-filling.
9. **Incremental sync.** Persist the last closed M5 timestamp as a watermark. Subsequent runs fetch only new closed bars and merge idempotently into the Parquet partitions.

> **Broker history note:** MT5 history depth is broker-dependent. The puller should request the full 20-year range and verify what is actually available. A production deployment should confirm `XAU/USD` M5 depth with the broker before go-live and alert operations if the configured minimum coverage is not met.

### 3.5 Resampling M5 into Higher Timeframes

Higher timeframes are generated from validated M5 bars using Polars or Pandas `resample` logic. Resampling is session-aware and point-in-time correct.

| Target | Resample Rule | Boundary Alignment |
|---|---|---|
| `M15` | `15m` / `15min` | Anchored to the M5 grid and broker session start |
| `M30` | `30m` / `30min` | Anchored to the M5 grid and broker session start |
| `1H` | `1h` / `60min` | Broker session timezone, not a naive rolling window |
| `4H` | `4h` | Broker `H4` session boundaries configured from MT5 metadata |
| `Daily (D1)` | `1D` | Broker daily rollover (`SESSION_ROLLOVER`), not automatically UTC midnight |
| `Weekly (W1)` | `1W-SUN` | Broker weekly boundary, normally ending with the Friday close / Sunday week label |
| `Monthly (MN1)` | `1MS` | First day of the configured session month |

**Aggregation rules**

| Column | Rule |
|---|---|
| `bar_open_utc` | First M5 bar timestamp in the bucket |
| `open` | First M5 `open` |
| `high` | Maximum M5 `high` |
| `low` | Minimum M5 `low` |
| `close` | Last M5 `close` |
| `tick_volume` | Sum of M5 `tick_volume` |
| `real_volume` | Sum of M5 `real_volume` |
| `spread` | Mean spread for the bucket; optionally store `spread_max` |
| `m5_bars` | Count of M5 bars contributing to the bucket |
| `is_complete` | `True` only after the bucket close time has passed |

**Implementation rules**

1. **Use broker session time.** MT5 epoch timestamps are broker-server timestamps. Store a normalized UTC timestamp plus the configured server timezone so higher-timeframe boundaries match MT5 `H4`, `D1`, `W1`, and `MN1` bars.
2. **Do not mix forming and closed data.** Historical Parquet contains closed bars only. While live, the current forming bucket exists only in memory with `is_complete=False`; it is appended to the historical layer only after it closes.
3. **Recompute the last two bars.** On each incremental update, rebuild the current and immediately preceding higher-timeframe bucket from M5 to absorb late corrections or out-of-order ticks.
4. **Do not invent bars.** Missing M5 periods remain missing. Never forward-fill prices across broker holidays, weekends, or outages.
5. **Reconcile against MT5 native bars.** Periodically compare a rolling sample of resampled `1H`, `4H`, `D1`, `W1`, and `MN1` bars with native MT5 bars to detect timezone, rollover, or DST mismatches.
6. **Label bars consistently.** `bar_open_utc` is the canonical timestamp. A bar is actionable only after its close, calculated as `bar_open_utc + timeframe duration` in the configured market calendar.

### 3.6 OHLCV Parquet Schema

| Column | Type | Required | Description |
|---|---|---:|---|
| `symbol` | `dictionary<string>` | Yes | Canonical instrument key, e.g. `XAUUSD` |
| `bar_open_utc` | `timestamp[ns, UTC]` | Yes | Open time of the candle in UTC |
| `open` | `float64` | Yes | Opening price |
| `high` | `float64` | Yes | Highest price in the bucket |
| `low` | `float64` | Yes | Lowest price in the bucket |
| `close` | `float64` | Yes | Closing price |
| `tick_volume` | `int64` | Yes | Aggregated tick volume |
| `real_volume` | `int64` | No | Exchange/broker real volume when supplied |
| `spread` | `float32` | Recommended | Mean spread in points for the bucket |
| `m5_bars` | `int16` | Higher TFs | Number of M5 bars used in the aggregate |
| `is_complete` | `boolean` | Live cache | True only for a closed bucket |

---

## 4. Supply and Demand Zone Classification

Pipeline A scans the 20-year dataset to identify Supply & Demand zones and classifies every valid zone into one of two distinct tiers:

1. **Major Supply & Demand Zones (Institutional / High-Priority)**
2. **Weaker Supply & Demand Zones (Minor / Intraday / Mitigated)**

The tier is a first-class model feature and a hard entry-priority rule. It is not a post-hoc label added only during reporting.

### 4.1 Zone Detection Algorithm

For each timeframe, the extractor performs the following sequence:

1. **Compute volatility and structure.** Calculate `ATR(14)`, swing highs/lows using configurable left/right lookback bars, and local higher-high/higher-low/lower-high/lower-low structure.
2. **Find consolidation bases.** Scan for compact base windows where consecutive candles overlap tightly and the base range is small relative to ATR (for example, `base_range <= BASE_ATR_MULTIPLE * ATR`, with a maximum base duration). Thresholds live in `config.py`.
3. **Detect displacement.** Require an explosive departure from the base, measured by candle body and/or multi-candle close-to-close move relative to ATR. Major-zone qualification requires displacement **greater than 2x ATR**.
4. **Detect Fair Value Gap (FVG).** Confirm a three-candle imbalance left by the departure:
   - Bullish FVG: `low[n] > high[n-2]`.
   - Bearish FVG: `high[n] < low[n-2]`.
5. **Detect Break of Structure (BOS).** Confirm that the departure closes through the prior opposing swing high (for demand) or swing low (for supply), not merely wicks through it.
6. **Define zone boundaries.** Build a rectangular zone from the origin base:

| Zone Side | Proximal Edge | Distal Edge |
|---|---|---|
| Demand | Top of the origin base (first return level) | Bottom of the origin base wick (invalidation level) |
| Supply | Bottom of the origin base (first return level) | Top of the origin base wick (invalidation level) |

7. **Create the zone record at confirmation.** The zone exists in the historical catalog only from the confirmation candle close onward.
8. **Replay lifecycle events.** Future candles update touch count, penetration depth, mitigation state, and invalidation without rewriting what was knowable at earlier timestamps.
9. **Assign tier and reason.** Classify as Major or Weaker using timeframe, displacement, FVG, BOS, freshness, mitigation history, and higher-timeframe trend alignment.

### 4.2 Major vs. Weaker Zones

#### Major Supply & Demand Zones (Institutional / High-Priority)

Major zones are institutional swing levels. They are eligible for primary swing/position entries and receive the highest priority in setup ranking.

A zone qualifies as **Major** when all of the following are true:

- **Higher timeframe:** Formed on `Monthly (MN1)`, `Weekly (W1)`, `Daily (D1)`, or `4H`.
- **Tight consolidation base:** A clearly compressed origin range before departure.
- **Explosive displacement:** Departure momentum is **greater than 2x ATR**.
- **Fair Value Gap:** The departure leaves a valid, unfilled or only lightly traded FVG.
- **Break of Structure:** The departure breaks major opposing market structure (BOS).
- **Freshness:** The zone is **unmitigated (fresh)** or only minimally tested, with no close beyond its distal edge.
- **Trend context:** Aligned with, or not directly opposed by, the dominant higher-timeframe trend. Counter-trend zones are downgraded to Weaker by default.

Major zones are used as the primary context for the top-down entry workflow. A high-probability long candidate requires a Major Demand zone; a high-probability short candidate requires a Major Supply zone.

#### Weaker Supply & Demand Zones (Minor / Intraday / Mitigated)

Weaker zones are secondary reaction levels. They are used as short-term liquidity targets, partial-profit areas, and intraday reaction levels rather than primary swing entries.

A zone is classified as **Weaker** when one or more of the following apply:

- **Lower timeframe:** Formed on `1H`, `M30`, or `M15`.
- **Weaker departure momentum:** Displacement is not greater than `2x ATR`, lacks clean expansion, or fails to leave a meaningful FVG.
- **Partial mitigation or repeated retests:** The zone has already been partially mitigated, traded into deeply, or retested multiple times.
- **Counter-trend location:** The zone is against the higher-timeframe trend.
- **Downgraded Major:** A former Major zone that has been partially mitigated or repeatedly tested is downgraded to Weaker while still structurally valid.

By default, Weaker zones cannot trigger primary swing entries. They may be used for:

- Profit-taking before price reaches a more distant Major zone.
- Short-term reversal monitoring in explicitly enabled secondary strategies.
- Marking liquidity magnets and intraday reaction levels for the narrator and dashboard.

### 4.3 Zone Classification Matrix

| Property | Major Supply & Demand Zones | Weaker Supply & Demand Zones |
|---|---|---|
| Priority label | Institutional / High-Priority | Minor / Intraday / Mitigated |
| Timeframes | `Monthly (MN1)`, `Weekly (W1)`, `Daily (D1)`, `4H` | `1H`, `M30`, `M15`; downgraded HTF zones |
| Origin pattern | Tight consolidation base | Loose or small base; weaker departure |
| Departure momentum | `> 2x ATR` | `<= 2x ATR` or no clean expansion |
| Fair Value Gap | Required and meaningful | Optional or weak |
| Break of Structure | Required | Optional or minor internal structure |
| Freshness | Fresh or minimally tested | Partially mitigated or retested multiple times |
| HTF trend alignment | Aligned / supportive | Against HTF trend by default |
| Primary use | Primary swing entries and trade context | Targets, partial profits, secondary reaction levels |
| Scorer treatment | Positive zone-strength feature | Penalized feature; not a primary entry trigger |

### 4.4 Zone Lifecycle

Zone state changes are deterministic and configurable:

| State | Definition | Tier Impact |
|---|---|---|
| `fresh` | Zero touches after confirmation | Eligible for Major if all Major criteria pass |
| `minimally_tested` | One shallow touch below `MINIMAL_TEST_DEPTH`, closing back outside the zone | May remain Major |
| `partially_mitigated` | Penetration of `25-50%` of zone depth or multiple shallow retests | Downgraded to Weaker |
| `mitigated` | At least `50%` of the zone has been consumed by price | Weaker or inactive depending on remaining structure |
| `invalidated` | Candle closes beyond the distal edge by the configured ATR buffer | Remove from active entries; keep for research |
| `expired` | Zone exceeds maximum age for its timeframe without a valid reaction | Remove from active entries; keep for audit |

All state transitions are stored as point-in-time events. Backtests and live scoring must never use a later state to justify an earlier trade.

### 4.5 Zone Parquet Schema

Zones are stored under `data/zones/<SYMBOL>/major/` and `data/zones/<SYMBOL>/weaker/`.

| Column | Type | Description |
|---|---|---|
| `zone_id` | `string` | Deterministic ID derived from symbol, timeframe, side, and origin timestamps |
| `symbol` | `dictionary<string>` | Canonical instrument |
| `timeframe` | `dictionary<string>` | One of the 8 supported timeframes |
| `side` | `dictionary<string>` | `demand` or `supply` |
| `tier` | `dictionary<string>` | `major` or `weaker` |
| `tier_reason` | `list<string>` | Machine-readable reasons for the classification |
| `origin_start_utc` | `timestamp[ns, UTC]` | Start of the consolidation base |
| `origin_end_utc` | `timestamp[ns, UTC]` | End of the base before displacement |
| `confirmed_at_utc` | `timestamp[ns, UTC]` | Close time of the confirming displacement/FVG/BOS candle |
| `proximal` | `float64` | First return edge of the zone |
| `distal` | `float64` | Invalidation edge of the zone |
| `zone_height_atr` | `float64` | Zone height normalized by ATR |
| `displacement_atr` | `float64` | Departure magnitude in ATR units |
| `fvg_low` | `float64` | Lower bound of the departure FVG, if present |
| `fvg_high` | `float64` | Upper bound of the departure FVG, if present |
| `bos_level` | `float64` | Broken market-structure level |
| `htf_trend_aligned` | `boolean` | Whether the zone agrees with higher-timeframe trend |
| `state` | `dictionary<string>` | Current lifecycle state |
| `touch_count` | `int32` | Number of retests after confirmation |
| `max_penetration_pct` | `float32` | Deepest penetration as a percentage of zone height |
| `invalidated_at_utc` | `timestamp[ns, UTC]` | Invalidation time, when applicable |
| `extractor_version` | `string` | Reproducible extractor ruleset version |

---

## 5. Liquidity Sweep and Entry Logic

The live engine uses a strict top-down workflow. Price must be in the correct higher-timeframe location before lower-timeframe execution signals are considered.

### 5.1 Top-Down Entry Workflow

```text
[1] Higher-timeframe context
    - Dominant trend and premium/discount location
    - Active Major Supply or Major Demand zone
                |
                v
[2] Price enters the Major zone
    - Evaluated on closed M5/M15 candles
    - Zone must still be active and not invalidated
                |
                v
[3] Lower-timeframe Liquidity Sweep (M15/M5)
    - Wick beyond swing high/low or session high/low
    - Candle closes back inside the prior range
                |
                v
[4] Market Structure Shift (MSS)
    - M15 close through the most recent internal opposing swing
    - M5 may confirm or refine timing
                |
                v
[5] Fair Value Gap (FVG)
    - Imbalance appears in the confirmation/displacement leg
    - Defines the preferred entry area
                |
                v
[6] AI + Globar gates
    - ML Trade Scorer win probability
    - Globar news module blackout check
    - Spread, exposure, session, and risk checks
                |
                v
[7] Execute and explain
    - Master MT5 order
    - Follower fan-out
    - Globar/Supabase alert and LLM explanation
```

If any required step fails, the setup is rejected. A price tap into a zone without a sweep, MSS, and FVG is not a primary entry.

### 5.2 Liquidity Pools

The sweep detector tracks these liquidity references on M15/M5:

- Confirmed swing highs and swing lows (fractal/structure lookback).
- Equal highs and equal lows within a tick/ATR tolerance.
- Previous day high and low.
- Session highs and lows for Asia, London, and New York sessions.
- Previous week high and low, and major intraday highs/lows.
- Optional round-number gold levels if enabled in configuration.

A pool remains active until price sweeps it or it is invalidated by the configured structure rules.

### 5.3 Liquidity Sweep Rules

A **Liquidity Sweep** requires:

1. Price trades beyond a tracked liquidity pool by at least the configured minimum tick or ATR penetration threshold.
2. The candle wick takes the liquidity, but the candle closes back inside the prior pool/range rather than accepting beyond it.
3. Reclaim occurs within the configured number of M5/M15 bars.
4. For a primary setup, the sweep occurs while price is at or inside an active **Major Supply/Demand zone**.

Directional definitions:

| Direction | Sweep Event | Required Reclaim |
|---|---|---|
| Long / Demand | Wick below swing low, equal lows, session low, or prior day low | Close back above the swept level / inside the range |
| Short / Supply | Wick above swing high, equal highs, session high, or prior day high | Close back below the swept level / inside the range |

A sweep outside a Major zone is not a primary entry. It may be logged for research or for an explicitly enabled secondary strategy using Weaker zones.

### 5.4 Market Structure Shift (MSS) and FVG Confirmation

After a valid sweep:

- **Long confirmation:** On M15 (with M5 refinement), price closes above the most recent internal lower high, showing a Market Structure Shift. The displacement leg should leave a bullish FVG (`low[n] > high[n-2]`).
- **Short confirmation:** On M15 (with M5 refinement), price closes below the most recent internal higher low. The displacement leg should leave a bearish FVG (`high[n] < low[n-2]`).
- **BOS vs. MSS:** BOS is the higher-timeframe break that created the Major zone context. MSS is the lower-timeframe shift that confirms the live reaction after the sweep.
- **FVG entry reference:** The FVG marks the preferred pullback zone. If price fully fills and closes through the FVG before entry, the candidate is invalidated.

### 5.5 Entry, Stop, and Target Rules

The following rules are configurable defaults:

| Parameter | Demand / Long Setup | Supply / Short Setup |
|---|---|---|
| Entry trigger | Limit at FVG midpoint/edge, or market on confirmed MSS close if `ALLOW_MARKET_ENTRY=true` | Mirror of long logic |
| Stop loss | Below sweep wick low minus `STOP_BUFFER_ATR * ATR` | Above sweep wick high plus `STOP_BUFFER_ATR * ATR` |
| Structural invalidation | M5/M15 close below Major Demand distal edge | M5/M15 close above Major Supply distal edge |
| Target 1 | Nearest liquidity pool or Weaker zone | Nearest liquidity pool or Weaker zone |
| Target 2 | Opposing Major Supply/Demand zone or HTF liquidity | Opposing Major Demand/Supply zone or HTF liquidity |
| Minimum reward/risk | Configurable minimum, e.g. `MIN_RR >= 2.0` | Configurable minimum |

Position size is calculated from account equity, entry price, stop distance, tick value, and `RISK_PER_TRADE_PCT`. It is then normalized to broker volume limits and risk caps.

### 5.6 Hard Rejection Conditions

The candidate is rejected and logged when any of the following occur:

- No active Major zone in the direction of the setup.
- No valid Liquidity Sweep at or inside the zone.
- No MSS close on M15/M5.
- No valid FVG or the FVG is already invalidated.
- ML score is below `EXECUTE_SCORE_MIN`.
- Globar news feed reports a high-impact event inside the blackout window, or the feed is stale/unavailable.
- Live data is stale, M5 bars are out of sequence, or spread exceeds `MAX_SPREAD_POINTS`.
- Daily loss limit, maximum open positions, maximum exposure per symbol, or margin limits are exceeded.
- Model artifact, feature schema, or Parquet zone catalog is missing, stale, or checksum-mismatched.
- The Master MT5 terminal is disconnected or not in automated-trading mode.

---

## 6. AI Trade Scorer

### 6.1 Model Overview

The **ML Trade Scorer** is an XGBoost or LightGBM classifier trained on the 20-year Parquet dataset. It estimates the probability that a confirmed Liquidity Sweep setup reaches its defined trade outcome before being invalidated.

The model consumes a multi-timeframe feature vector and outputs a calibrated win probability in `[0, 1]`, converted to a `0-100%` score:

```text
calibrated_probability = calibrator.transform(model.predict_proba(X)[:, 1])
score = round(calibrated_probability * 100, 2)
```

The score is a probability estimate under the strategy's historical assumptions, not a guarantee of profit. Model calibration is mandatory: an uncalibrated classifier must not be used for live thresholds.

### 6.2 Training Pipeline

1. **Generate setup events.** Replay the 20-year dataset chronologically and emit one candidate record for every zone entry that reaches the sweep/MSS/FVG stage.
2. **Freeze features at decision time.** Include only values observable at or before the confirming candle close. Never use future zone state, future mitigation, or post-entry price action as an input feature.
3. **Create outcome labels.** Use a triple-barrier or fixed-R outcome definition: target hit, stop hit, timeout, or invalidation. Include spread, commission, slippage, and swap assumptions.
4. **Split walk-forward.** Use chronological train/validation/out-of-sample folds with a purge/embargo period so overlapping trade outcomes do not leak across folds.
5. **Train the classifier.** Start with XGBoost; support LightGBM as a drop-in alternative from configuration.
6. **Calibrate probabilities.** Use isotonic regression or Platt scaling on a validation fold. Measure Brier score and reliability curves.
7. **Evaluate by regime and tier.** Report metrics separately for Major vs. Weaker zones, long vs. short, timeframe, session, volatility regime, and news-filtered trades.
8. **Persist versioned artifacts.** Write the model, calibrator, feature schema, training metadata, and evaluation report under `models/` and `outputs/`.

### 6.3 Feature Groups

| Feature Group | Example Features | Purpose |
|---|---|---|
| Zone strength | `tier` (Major/Weaker), source timeframe, `zone_height_atr`, `displacement_atr`, `touch_count`, `max_penetration_pct`, `zone_age_bars` | Quantify institutional quality and freshness |
| Zone structure | Has FVG, FVG size, BOS distance, HTF trend alignment, premium/discount location | Measure structural quality |
| Liquidity sweep | Pool type (swing, equal, session, prior day), penetration depth in ATR/ticks, reclaim strength, volume ratio | Measure stop-run quality and rejection |
| MSS confirmation | Displacement of MSS leg in ATR, close location in range, bars since sweep, internal structure distance | Measure confirmation quality |
| Multi-timeframe context | M5/M15/M30/1H/4H/D1/W1/MN1 trend state, ATR percentile, distance to Major zone, distance to opposing zone | Capture top-down alignment |
| Volatility and session | ATR percentile, base compression, candle body/ATR, session label, time since session open | Capture regime and timing |
| Execution conditions | Current spread, spread percentile, tick volume, day-of-week, time-to-news | Penalize expensive or risky execution |
| Asset context | Optional DXY/USD strength features, correlated pair state | Provide macro/currency context for forex and gold |

### 6.4 Score Thresholds

Thresholds are configuration values and are validated during backtesting:

| Score Band | Default Behavior | Meaning |
|---|---|---|
| `>= EXECUTE_SCORE_MIN` (default `75`) | Eligible for execution if all hard gates pass | High-confidence setup |
| `WATCH_SCORE_MIN` to `EXECUTE_SCORE_MIN - 1` (default `60-74.99`) | Watchlist/dashboard alert or paper-only; no live order by default | Moderate setup |
| `< WATCH_SCORE_MIN` | Reject | Low-probability setup |

`EXECUTE_SCORE_MIN` and `WATCH_SCORE_MIN` must be tuned on out-of-sample walk-forward results. News locks, spread limits, risk limits, and data-integrity checks always override the score.

### 6.5 Backtesting Standards

Backtests must use the same chronological event replay and cost model as live evaluation:

- No look-ahead in zone confirmation, lifecycle state, feature generation, or model scoring.
- Simulate fills conservatively: next-bar or FVG-limit fill assumptions must be documented; slippage and spread are applied on entry and exit.
- Include swap/financing costs for multi-day trades and commission per lot where applicable.
- Prevent overlapping folds from leaking labels across walk-forward splits.
- Test both with and without the Globar news lock so its effect is measurable.
- Report:
  - Number of trades, win rate, average win/loss, expectancy in R, profit factor.
  - Maximum drawdown, Sharpe/Sortino where meaningful, recovery factor.
  - Calibration metrics (Brier score, log loss, reliability curve).
  - Precision and expectancy by score bucket and by Major vs. Weaker zone.
  - Rejection-reason counts and performance during high-impact news.
  - Sensitivity to spread, slippage, stop buffer, and execution latency.

### 6.6 Model Artifacts and Versioning

```text
models/
|-- xauusd_scorer_v1.json          # XGBoost JSON or LightGBM model artifact
|-- xauusd_scorer_v1_calibrator.json
|-- feature_schema.json            # Ordered feature names, dtypes, defaults, hash
`-- metadata.json                  # Training range, params, metrics, git commit, timestamp
```

The live engine loads only artifacts whose `feature_schema.json` hash matches the runtime feature builder and whose metadata is newer than the configured minimum release. Mismatch blocks live entries.

---

## 7. Globar Integration and LLM News and Narrator Module

Globar is the system of record for user-facing messaging, news, and trade alerts. The **LLM News & Narrator Module** connects the trading engine to Globar's news feed and messaging feed through Supabase and signed webhooks.

### 7.1 Integration Architecture

```text
                          +----------------------+
                          |   Globar web app     |
                          |  (Next.js / users)   |
                          +----------+-----------+
                                     | Supabase JS / Realtime
                                     v
+----------------------+   +----------------------+   +------------------------+
| Globar news module   |<->| Supabase / Postgres  |<->| Messaging feed         |
| high-impact calendar |   | RLS + service access |   | channels / messages    |
+----------+-----------+   +----------+-----------+   +-----------+------------+
           |                          ^                           ^
           | read event               | trade_events              | messages
           v                          | copy_executions           | webhook
+-----------------------------------------------------------------------------+
|                    GLOBAR AI TRADING ENGINE (Windows)                       |
|  news gate --> risk/execution --> copy fan-out --> LLM narrator --> publish |
+-----------------------------------------------------------------------------+
```

The service-role key and MT5 credentials stay on the backend. They must never be shipped to the frontend or embedded in public configuration.

### 7.2 News Gate

The synchronous **News Gate** protects the engine from entering around high-impact events.

1. **Ingest events.** Read Globar's news module table/view or API. Normalize fields: event ID, title, effective time UTC, impact level, affected currencies, affected symbols, and source.
2. **Map impact to markets.** For `XAU/USD`, treat high-impact USD, gold, rates, inflation, employment, and central-bank events as relevant. Additional forex pairs use their base/quote currencies.
3. **Apply blackout windows.** Block new entries when `now` is within `[event_time - NEWS_PAUSE_BEFORE_MIN, event_time + NEWS_PAUSE_AFTER_MIN]` for a relevant event at or above `NEWS_MIN_IMPACT`.
4. **Handle open trades.** By default, pause new entries only. Optional configuration can tighten stops, cancel pending orders, or close positions before selected high-impact events.
5. **Fail closed on stale news.** If the news feed is unreachable, misconfigured, or older than `NEWS_MAX_STALENESS_MIN`, block new entries and emit an operational alert. Manual override must be audited and explicitly confirmed.
6. **Record the decision.** Write the blocking event ID, impact, and window to `trade_events` and structured logs.

### 7.3 LLM Narrator Module

The **LLM Narrator Module** converts deterministic trade context into a concise, plain-English explanation for Globar users.

The narrator:

- Runs **after** the engine has computed the trade decision and risk plan; it never chooses direction, size, or execution.
- Receives a structured payload containing exact numbers rather than free-form guesses.
- Must use only the supplied levels, score, event context, and execution results.
- Produces a short explanation covering: setup location, zone tier, sweep, MSS/FVG confirmation, ML score, news status, risk, Master fill, and follower mirroring summary.
- Is validated for required fields and prohibited claims before publishing.
- Falls back to a deterministic template if the LLM is unavailable or returns invalid output.

Example narrator payload:

```json
{
  "trade_id": "XAUUSD-2026-12-21-0007",
  "symbol": "XAUUSD",
  "direction": "long",
  "zone": {
    "timeframe": "4H",
    "tier": "major",
    "side": "demand",
    "proximal": 4312.5,
    "distal": 4298.0
  },
  "sweep": {
    "pool": "prior_session_low",
    "level": 4304.2,
    "reclaim_close": 4308.7
  },
  "mss": {
    "timeframe": "M15",
    "broken_level": 4316.4
  },
  "fvg": {
    "low": 4307.1,
    "high": 4311.8
  },
  "score": 82.4,
  "news_gate": "open",
  "risk": {
    "entry": 4309.5,
    "stop": 4295.8,
    "target": 4342.0,
    "risk_reward": 2.38
  },
  "master_fill": {
    "status": "filled",
    "volume": 0.25,
    "price": 4309.6
  },
  "followers": {
    "total_eligible": 200,
    "filled": 198,
    "skipped": 2
  }
}
```

### 7.4 Publishing Trade Alerts to Globar

Trade events are written to Supabase and/or delivered to `GLOBAR_WEBHOOK_URL`:

- `event_type`: `setup_detected`, `entry_blocked`, `trade_opened`, `trade_modified`, `trade_closed`, `copy_summary`, or `engine_alert`.
- The engine posts the narrator's explanation to Globar's messaging feed through the configured `messages` table, webhook, or both.
- Include machine-readable metadata alongside the human-readable message so the Globar UI can render cards, charts, and status badges.
- Publish follower summaries after fan-out completes, including successes, skips, rejections, and reconciliation mismatches.
- Use retries with exponential backoff and signed webhook requests. Do not block order execution on narrator latency.

### 7.5 Supabase Data Contract

Table names below are logical defaults and must be mapped to the existing Globar schema through environment variables.

| Logical Table | Direction | Key Fields | Purpose |
|---|---|---|---|
| `news_events` / existing news module | Read | `id`, `effective_at`, `impact`, `currencies`, `title` | News gate and narrator context |
| `messages` | Write | `channel_id`, `author_id`, `content`, `metadata` | Globar messaging-feed explanations |
| `trade_events` | Write | `trade_id`, `event_type`, `symbol`, `payload`, `created_at` | Immutable audit trail and UI updates |
| `trade_alerts` | Write | `trade_id`, `severity`, `title`, `body`, `read_at` | User-facing alert cards, if used |
| `copy_executions` | Write | `master_ticket`, `follower_account_id`, `status`, `volume`, `error` | Master-to-follower execution audit |
| `follower_accounts` | Read | `account_id`, `broker`, `status`, `allocation_mode`, `multiplier` | Followers eligible for mirroring |
| `engine_heartbeats` | Write | `engine_id`, `mode`, `last_bar_utc`, `mt5_connected`, `model_version`, `news_status` | Health monitoring |

All writes from the backend use the Supabase service-role key over a server-side connection. Frontend users access only RLS-protected views or Realtime channels.

---

## 8. Master-to-Follower Trade Mirroring (1 to 200 Accounts)

The engine mirrors trades from **1 Master MT5 account** to up to **200 follower accounts** with per-account risk policies, idempotency, and reconciliation.

### 8.1 MT5 Constraint

The Python `MetaTrader5` package connects to one installed terminal instance logged into one account. A single process cannot safely multiplex 200 accounts by rapidly calling `mt5.login()` while orders are live. For a production 200-account fan-out, use one of these architectures:

1. **Preferred: broker copy-trading infrastructure.** Execute the Master order in Python, then send an allocation/fill event to the broker's PAMM/MAM/copy-trading service or Manager API. The engine still records every follower result in Supabase and reconciles state.
2. **Alternative: Windows MT5 terminal pool.** Run a pool of MT5 terminals or Windows worker sessions, one per follower account, behind a queue. Each worker is responsible for one account and reports normalized execution results back to the engine.

### 8.2 Fan-Out Topology

```text
[ Master MT5 terminal: 1 account ]
                |
                | filled/modified/closed event
                | key = master_ticket:event_type:revision
                v
    [ Copy / Allocation Engine ]
       |                     |
       | Preferred           | Alternative
       v                     v
[ Broker PAMM/MAM      [ Windows MT5 terminal pool ]
  or Manager API ]       [ one session per follower  ]
       |                     |
       +----------+----------+
                  |
                  v
        [ Up to 200 follower accounts ]
                  |
                  v
   [ Supabase copy_executions + Globar alerts ]
```

### 8.3 Fan-Out Algorithm

For every Master execution event:

1. **Freeze the Master event.** Capture `master_ticket`, symbol, side, filled volume, entry price, stop loss, take profit, magic number, event type, and revision.
2. **Create an idempotency key.** Use `master_ticket:event_type:revision` and store it before dispatching follower jobs. A retry must never create a duplicate follower order.
3. **Load active followers.** Select accounts with `status=active`, matching broker/symbol permissions, and remaining risk capacity.
4. **Calculate follower volume.** Apply the follower's allocation policy:

```text
base_volume = master_filled_volume * follower_multiplier

# equity-scaling mode (optional)
equity_ratio = min(1.0, follower_equity / master_equity)
scaled_volume = base_volume * equity_ratio

# normalize to broker constraints
final_volume = clamp(
    round_down_to_step(scaled_volume, symbol.volume_step),
    symbol.volume_min,
    min(symbol.volume_max, follower.max_lots)
)
```

5. **Check risk and margin.** Reduce or skip the follower if required margin exceeds `MAX_MARGIN_UTILIZATION`, the trade exceeds `MAX_RISK_PER_TRADE_PCT`, or the account is in a restricted state.
6. **Dispatch per-account jobs.** Use a worker queue with per-broker rate limits and bounded concurrency so 200 simultaneous order requests do not trigger broker throttling.
7. **Send follower order.** Include a deterministic comment/magic number and capture `retcode`, order ticket, deal ticket, filled volume, price, and broker message.
8. **Handle partial fills.** Mirror the actually filled volume. Do not assume full fill because the Master got a full fill.
9. **Persist outcomes.** Write one `copy_executions` row per follower per event, including skips and errors.
10. **Reconcile continuously.** Periodically compare Master open positions/orders with follower open positions/orders and repair drift according to policy.

### 8.4 Follower Volume and Policy Modes

| Mode | Formula / Behavior | Use Case |
|---|---|---|
| `multiplier` | `master_volume * follower_multiplier` | Standard proportional copy |
| `equity_ratio` | `master_volume * min(1, follower_equity / master_equity)` | Risk scaling by account size |
| `fixed` | Configured fixed lot per follower, subject to margin limits | Controlled pilot accounts |
| `disabled` | No mirroring for this account | Paused/opted-out follower |

Each follower may also define `max_lots`, `max_open_positions`, allowed symbols, account status, and a broker-specific symbol mapping (for example, `XAUUSD` on Master to `XAUUSD.a` on a follower).

### 8.5 Failure Handling and Reconciliation

| Failure | Engine Behavior |
|---|---|
| Invalid or below-minimum volume | Skip the follower, record reason, optionally notify Globar |
| Insufficient margin | Reduce to allowed size or skip based on follower policy |
| Requote / temporary price change | Retry with a bounded count and fresh price; never duplicate an existing ticket |
| Partial fill | Record filled volume and mirror remaining volume only if policy allows |
| Follower terminal offline | Queue until TTL; if expired, mark failed and alert |
| Broker rejection | Persist `retcode` and message; do not hammer retries |
| Duplicate response after timeout | Query by idempotency key/client order metadata before retrying |
| Master close / SL / TP | Fan out close/modify to all followers and verify final state |
| Orphaned follower position | Alert operations, flatten according to policy, and mark reconciliation incident |

Reconciliation runs at startup, on reconnect, after every close event, and on a fixed interval. The Master is the source of truth for intent, while each follower's broker state is the source of truth for actual execution.

---

## 9. Repository Structure

The standalone trading engine is organized around `data/`, `research/`, `models/`, `live/`, `config.py`, and `main.py`:

```text
globar-ai-trading-engine/
|-- README.md
|-- requirements.txt
|-- .env.example
|-- .gitignore
|-- config.py
|-- main.py
|-- data/
|   |-- raw/
|   |   `-- XAUUSD/
|   |       `-- M5/year=2006/part-00000.parquet
|   |-- processed/
|   |   `-- XAUUSD/
|   |       |-- M5/year=2006/part-00000.parquet
|   |       |-- M15/year=2006/part-00000.parquet
|   |       |-- M30/year=2006/part-00000.parquet
|   |       |-- 1H/year=2006/part-00000.parquet
|   |       |-- 4H/year=2006/part-00000.parquet
|   |       |-- D1/year=2006/part-00000.parquet
|   |       |-- W1/year=2006/part-00000.parquet
|   |       `-- MN1/year=2006/part-00000.parquet
|   |-- zones/
|   |   `-- XAUUSD/
|   |       |-- major/year=2026/zones.parquet
|   |       `-- weaker/year=2026/zones.parquet
|   `-- features/
|       `-- XAUUSD/setups/year=2026/part-00000.parquet
|-- research/
|   |-- __init__.py
|   |-- mt5_history.py          # M5 download, chunking, symbol resolution
|   |-- pull_data.py            # CLI orchestration for data ingestion
|   |-- validate_data.py        # OHLC, gaps, duplicates, coverage checks
|   |-- resample.py             # M5 -> all 7 higher timeframes
|   |-- zone_extractor.py       # Base, displacement, FVG, BOS detection
|   |-- zone_classifier.py      # Major vs Weaker classification and lifecycle
|   |-- liquidity_sweeps.py     # Liquidity pools, sweeps, MSS, FVG events
|   |-- features.py             # Point-in-time multi-timeframe feature builder
|   |-- backtest.py             # Event-driven cost-aware backtester
|   |-- train_scorer.py         # XGBoost/LightGBM training and calibration
|   `-- evaluate.py             # Walk-forward metrics and reports
|-- models/
|   |-- xauusd_scorer_v1.json
|   |-- xauusd_scorer_v1_calibrator.json
|   |-- feature_schema.json
|   `-- metadata.json
|-- live/
|   |-- __init__.py
|   |-- mt5_connector.py        # Single Master terminal connection and health
|   |-- market_data.py          # Closed M5 polling and MTF aggregation
|   |-- zone_monitor.py         # Active zone lookup and lifecycle updates
|   |-- sweep_detector.py       # Live Liquidity Sweep detection
|   |-- setup_engine.py         # MSS + FVG confirmation and candidate creation
|   |-- scorer.py               # Loads model, checks schema, scores 0-100%
|   |-- news_gate.py            # Globar news retrieval and blackout windows
|   |-- risk_manager.py         # Sizing, exposure, loss, spread, margin limits
|   |-- executor.py             # Master MT5 order placement/modification/close
|   |-- copy_trader.py          # 1 -> 200 allocation and fan-out orchestration
|   |-- reconciler.py           # Master/follower position and order reconciliation
|   |-- narrator.py             # LLM explanation with deterministic fallback
|   |-- globar_client.py        # Supabase and signed webhook integration
|   `-- state_store.py          # Local durable state, locks, idempotency keys
|-- scripts/
|   |-- install_windows.ps1
|   |-- run_live.ps1
|   `-- globar_schema.sql
|-- tests/
|   |-- test_resample.py
|   |-- test_zone_classification.py
|   |-- test_sweep_mss_fvg.py
|   |-- test_scorer.py
|   |-- test_news_gate.py
|   `-- test_copy_trader.py
|-- outputs/
|   `-- backtests/
`-- logs/
```

### Folder Responsibilities

| Path | Responsibility |
|---|---|
| `data/` | Parquet-only market data, zone catalogs, and feature datasets |
| `research/` | Pipeline A: ingestion, resampling, zone extraction, backtesting, model training |
| `models/` | Versioned scorer, calibrator, feature schema, and model metadata |
| `live/` | Pipeline B: live market data, signal logic, risk, execution, mirroring, Globar publishing |
| `config.py` | Typed, centralized configuration with no hardcoded secrets |
| `main.py` | Unified CLI entry point for research, backtests, diagnostics, and live execution |

Generated data, logs, secrets, and model binaries should be excluded from version control unless a release process explicitly requires a versioned artifact.

---

## 10. Installation and Configuration

### 10.1 Prerequisites

| Requirement | Minimum / Recommendation |
|---|---|
| Operating system | Windows 10/11 or Windows Server 2022, 64-bit |
| Python | 64-bit Python 3.11 (verify wheel support for the current `MetaTrader5` package) |
| MT5 terminal | One Master terminal installed and logged into the Master account |
| Follower access | Broker PAMM/MAM/copy API, Manager API, or a Windows MT5 terminal pool |
| Network | Stable always-on connection; low-latency VPS near the broker is recommended |
| Globar | Existing Supabase project, messaging channel, news module, and service-role access |
| Storage | SSD with space for 20-year M5 Parquet partitions, features, logs, and model artifacts |

### 10.2 Step-by-Step Installation

Run PowerShell as the deployment user on the Windows host:

```powershell
cd C:\Globar\globar-ai-trading-engine

py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip setuptools wheel

pip install MetaTrader5 pandas polars pyarrow xgboost scikit-learn supabase

# Optional modules used by the full implementation
pip install lightgbm python-dotenv pydantic httpx pyyaml
```

Verify the environment:

```powershell
python -c "import MetaTrader5, polars, pyarrow, xgboost, sklearn, supabase; print('Dependencies OK')"
```

`MetaTrader5` is a Windows-only package for the official Python integration. Do not attempt to run the live MT5 engine on Linux or macOS.

### 10.3 MT5 Terminal Setup

1. Install the 64-bit MetaTrader 5 terminal from the broker.
2. Log in to the **Master** account. Start with a **demo** account before using real funds.
3. Enable automated trading:
   - Open `Tools -> Options -> Expert Advisors`.
   - Enable `Allow automated trading`.
   - Enable the terminal's `Algo Trading` toolbar button.
4. Open `Market Watch` and add the exact broker symbol (for example, `XAUUSD` or `XAUUSD.a`).
5. Confirm the symbol's contract specification: point size, digits, tick size, contract size, volume min/step/max, and stop level.
6. Allow enough chart/history depth:
   - Set `Tools -> Options -> Charts -> Max bars in chart` to a sufficiently large value.
   - Download M5 history for the symbol and inspect the earliest available bar in the terminal.
   - Confirm with the broker that 20 years of M5 history is available; otherwise record the exact available coverage.
7. Note the terminal path, server name, account number, and password for `.env`. Keep credentials out of source control.
8. Keep the Master terminal running under the dedicated Windows service account. Do not run two live engine processes against the same account.
9. If using follower terminals, configure their mapping and credentials through the encrypted follower registry or broker copy-trading service.

### 10.4 Globar, Supabase, and LLM Setup

1. Use the existing Globar Supabase project. Do not create a separate incompatible database unless required.
2. Map the engine to the existing tables/views through environment variables:
   - News module table/view for event retrieval.
   - Messaging feed `messages` table or webhook endpoint for explanations.
   - `trade_events` and `copy_executions` tables for audit records.
   - `follower_accounts` table or encrypted secret store for follower policy metadata.
3. Configure Row Level Security so browser clients can read only their allowed channels/trades; the trading engine uses the service-role key server-side only.
4. Configure Supabase Realtime on the tables the Globar UI subscribes to.
5. Create a dedicated Globar author/system user for engine messages.
6. Set `GLOBAR_WEBHOOK_URL` and `GLOBAR_WEBHOOK_SECRET` if webhooks are enabled.
7. Configure the LLM API key and model name for the narrator. If no LLM is configured, the narrator must use the deterministic template.

### 10.5 Environment Variables

Create `.env` from `.env.example` and populate the values locally or through Windows environment variables:

| Variable | Required | Description |
|---|---:|---|
| `MT5_LOGIN` | Live | Master MT5 account number |
| `MT5_PASSWORD` | Live | Master MT5 account password |
| `MT5_SERVER` | Live | Broker server name exactly as shown in MT5 |
| `MT5_TERMINAL_PATH` | Recommended | Full path to `terminal64.exe` |
| `MT5_SYMBOL` | Yes | Canonical symbol, default `XAUUSD` |
| `MT5_SYMBOL_SUFFIX` | Optional | Broker suffix, e.g. `.a`; leave empty when symbol has no suffix |
| `MT5_SERVER_TZ` | Yes | Broker server timezone, e.g. `Europe/Nicosia` or fixed offset |
| `SESSION_ROLLOVER` | Yes | Broker daily session rollover time used for D1/W1/MN1 |
| `DATA_DIR` | Yes | Parquet data root, default `data` |
| `MODEL_DIR` | Yes | Model artifact root, default `models` |
| `MODEL_PATH` | Live | Active scorer artifact path |
| `MODEL_SCHEMA_PATH` | Live | Active feature schema path |
| `SUPABASE_URL` | Live | Globar Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Live | Server-side service-role key; never expose to frontend |
| `GLOBAR_NEWS_TABLE` | Recommended | News module table/view name |
| `GLOBAR_MESSAGES_TABLE` | Recommended | Messaging feed table, default `messages` |
| `GLOBAR_TRADE_EVENTS_TABLE` | Recommended | Trade audit table, default `trade_events` |
| `GLOBAR_AI_USER_ID` | Recommended | Author ID used for narrator messages |
| `GLOBAR_WEBHOOK_URL` | Optional | Signed webhook endpoint for alerts |
| `GLOBAR_WEBHOOK_SECRET` | Optional | HMAC secret for webhook verification |
| `LLM_API_KEY` | Optional | Narrator API key; fallback template used when absent |
| `LLM_MODEL` | Optional | Narrator model identifier |
| `EXECUTE_SCORE_MIN` | Yes | Minimum ML score for live execution, default `75` |
| `WATCH_SCORE_MIN` | Yes | Watchlist threshold, default `60` |
| `NEWS_PAUSE_BEFORE_MIN` | Yes | Blackout lead time, default `30` |
| `NEWS_PAUSE_AFTER_MIN` | Yes | Blackout trailing time, default `15` |
| `NEWS_MIN_IMPACT` | Yes | Minimum impact level that triggers a pause, e.g. `high` |
| `NEWS_MAX_STALENESS_MIN` | Yes | Max feed age before fail-closed pause |
| `RISK_PER_TRADE_PCT` | Live | Per-trade risk percentage |
| `MAX_DAILY_LOSS_PCT` | Live | Daily loss limit that disables new entries |
| `MAX_SPREAD_POINTS` | Live | Maximum allowed spread at entry |
| `DRY_RUN` | Safe default | `true` prevents real order submission |
| `COPY_TRADING_MODE` | Live | `broker_manager`, `broker_pamm_mam`, or `terminal_pool` |
| `FOLLOWER_COUNT_MAX` | Yes | Maximum follower accounts, default `200` |
| `COPY_ALLOCATION_MODE` | Yes | `multiplier`, `equity_ratio`, or `fixed` |
| `COPY_RETRY_MAX` | Yes | Bounded retry count for follower orders |
| `ENGINE_INSTANCE_ID` | Yes | Unique ID for lock, heartbeats, and logs |

### 10.6 `config.py` Contract

`config.py` must centralize typed settings and never contain secrets. A representative structure:

```python
from dataclasses import dataclass
from pathlib import Path
import os


@dataclass(frozen=True)
class Settings:
    symbol: str = os.getenv("MT5_SYMBOL", "XAUUSD")
    timeframes: tuple[str, ...] = (
        "M5", "M15", "M30", "1H", "4H", "D1", "W1", "MN1",
    )
    history_years: int = 20
    data_dir: Path = Path(os.getenv("DATA_DIR", "data"))
    model_dir: Path = Path(os.getenv("MODEL_DIR", "models"))
    execute_score_min: float = float(os.getenv("EXECUTE_SCORE_MIN", "75"))
    watch_score_min: float = float(os.getenv("WATCH_SCORE_MIN", "60"))
    news_pause_before_min: int = int(os.getenv("NEWS_PAUSE_BEFORE_MIN", "30"))
    news_pause_after_min: int = int(os.getenv("NEWS_PAUSE_AFTER_MIN", "15"))
    risk_per_trade_pct: float = float(os.getenv("RISK_PER_TRADE_PCT", "0.5"))
    max_spread_points: int = int(os.getenv("MAX_SPREAD_POINTS", "75"))
    dry_run: bool = os.getenv("DRY_RUN", "true").lower() == "true"
    copy_trading_mode: str = os.getenv("COPY_TRADING_MODE", "broker_manager")
    follower_count_max: int = int(os.getenv("FOLLOWER_COUNT_MAX", "200"))
```

Keep all zone, sweep, MSS, FVG, backtest, and model hyperparameters in this file or an imported typed configuration module. Record the configuration hash with every backtest and model release.

---

## 11. CLI Usage

`main.py` is the unified command-line entry point. All commands support `--help`.

| Command | Purpose |
|---|---|
| `doctor` | Check Python, MT5 connection, symbol, Parquet data, model, Supabase, news feed, and follower bridge |
| `pull` | Pull and validate M5 OHLCV from MT5 into Parquet |
| `resample` | Resample M5 Parquet into `M15`, `M30`, `1H`, `4H`, `D1`, `W1`, and `MN1` |
| `extract-zones` | Scan historical data and write Major and Weaker zone Parquet catalogs |
| `train-scorer` | Build setup features, walk-forward train/calibrate the ML model, and save artifacts |
| `backtest` | Run the cost-aware event-driven backtester and write a report |
| `live` | Run Pipeline B in `paper`, `demo`, or `live` mode |
| `reconcile` | Reconcile Master and follower accounts without starting the live loop |
| `status` | Print engine health, data coverage, active model, and latest heartbeat |

### 11.1 Complete Research-to-Live Workflow

```powershell
# 1. Verify configuration and connections
python main.py doctor

# 2. Pull 20 years of M5 history from MT5 and store it as Parquet
python main.py pull --symbol XAUUSD --timeframe M5 --years 20

# 3. Resample M5 into the 7 higher timeframes
python main.py resample --symbol XAUUSD --source M5 --targets M15 M30 1H 4H D1 W1 MN1

# 4. Extract and classify Supply & Demand zones
python main.py extract-zones --symbol XAUUSD --years 20

# 5. Train and calibrate the XGBoost scorer
python main.py train-scorer --symbol XAUUSD --algorithm xgboost --walk-forward 10

# 6. Run the historical backtest
python main.py backtest --symbol XAUUSD --start 2006-12-21 --end 2026-12-21

# 7. Validate live behavior without placing orders
python main.py live --symbol XAUUSD --mode paper

# 8. Validate with demo MT5 master and demo followers
python main.py live --symbol XAUUSD --mode demo --enable-copy

# 9. Start live execution and follower mirroring
python main.py live --symbol XAUUSD --mode live --enable-copy
```

### 11.2 Data Pulling Options

```powershell
# Request the configured 20-year window
python main.py pull --symbol XAUUSD --timeframe M5 --years 20

# Explicit date boundaries
python main.py pull --symbol XAUUSD --timeframe M5 --start 2006-12-21 --end 2026-12-21

# Pull and immediately build higher timeframes
python main.py pull --symbol XAUUSD --timeframe M5 --years 20 --resample-all

# Add another forex pair
python main.py pull --symbol EURUSD --timeframe M5 --years 20
```

The puller must write actual available coverage to the manifest and warn when the broker provides less than the requested 20 years.

### 11.3 Zone Extraction Options

```powershell
python main.py extract-zones --symbol XAUUSD --years 20
python main.py extract-zones --symbol XAUUSD --timeframes 4H D1 W1 MN1 --major-only
python main.py extract-zones --symbol XAUUSD --timeframes M15 M30 1H
```

The default extraction run processes all configured timeframes and writes both `major` and `weaker` Parquet partitions plus an extraction manifest.

### 11.4 Backtesting Options

```powershell
python main.py backtest `
  --symbol XAUUSD `
  --start 2006-12-21 `
  --end 2026-12-21 `
  --model models/xauusd_scorer_v1.json `
  --score-threshold 75 `
  --walk-forward
```

Use `--report-dir outputs/backtests/xauusd_v1` to preserve the report, trade list, equity curve data, rejection summary, and configuration hash.

### 11.5 Live Execution Modes

| Mode | Market Data | Master Orders | Follower Orders | Purpose |
|---|---|---|---|---|
| `paper` | Live MT5 data | No | No | Validate signals, scoring, news gate, and logs |
| `demo` | Demo MT5 data | Demo account | Demo follower accounts | Validate execution and 1-to-200 fan-out |
| `live` | Real MT5 data | Real Master account | Real followers, if `--enable-copy` | Production trading |

```powershell
python main.py live --symbol XAUUSD --mode paper
python main.py live --symbol XAUUSD --mode demo --enable-copy
python main.py live --symbol XAUUSD --mode live --enable-copy
```

The live process must acquire a single-instance lock and refuse to start if another engine instance is already active for the same Master account.

---

## 12. Live Operations (24/5)

### 12.1 Startup Sequence

1. Acquire the engine instance lock and verify no duplicate process is running.
2. Load and validate configuration, secrets presence, session timezone, and risk limits.
3. Load the active Parquet zone catalog and verify its manifest/checksum.
4. Load the ML model, calibrator, and feature schema; verify the schema hash.
5. Connect to the Master MT5 terminal and verify login, symbol specification, and `Algo Trading` status.
6. Connect to Supabase and verify access to news, messages, trade events, and heartbeats.
7. Query the Globar news feed and confirm it is fresh.
8. Reconcile Master open positions and orders against follower state.
9. Warm up live M5/M15/.../MN1 aggregators from the latest closed Parquet bars.
10. Enter the closed-M5 processing loop and begin heartbeats.

### 12.2 Runtime Safeguards

| Safeguard | Behavior |
|---|---|
| Closed-bar processing | Evaluate signals only when the M5/M15 candle is complete |
| Single-instance lock | Prevent duplicate orders and duplicate fan-out from two processes |
| Stale-data guard | Block entries when the latest M5 close is older than `MAX_DATA_AGE_SECONDS` |
| MT5 reconnect | Reconnect with bounded exponential backoff; re-sync bars and positions after reconnect |
| News fail-closed | Block new entries when the news feed is stale or unavailable |
| Spread filter | Block entries when spread exceeds `MAX_SPREAD_POINTS` |
| Loss limits | Disable new entries after `MAX_DAILY_LOSS_PCT`; resume only after explicit review/reset |
| Exposure limits | Cap open positions, symbol exposure, and margin utilization |
| Model integrity | Refuse trading if model/schema checksum does not match |
| Order idempotency | Use deterministic `client_order_id`/idempotency keys for Master and follower orders |
| Follower reconciliation | Detect and resolve missing, extra, or mismatched follower positions |
| Heartbeat | Persist last bar, connection, model, news, and follower health to Supabase |

### 12.3 24/5 Scheduling on Windows

- Run the engine as a Windows Service (for example, via NSSM) or as a scheduled task under a dedicated service account.
- Start before the market open and stop after the weekly close; perform maintenance during the weekend.
- Use a low-latency Windows VPS close to the broker when possible.
- Enable automatic recovery with a bounded restart policy and alert on repeated crash loops.
- Keep the Windows clock synchronized (NTP) and record clock drift in health checks.
- Respect broker holidays, maintenance windows, and symbol trading sessions.
- Do not restart during an open Master position unless reconciliation is running.

### 12.4 Logging and Monitoring

Use structured JSON logs with a correlation ID per setup/trade:

- `setup_id`, `trade_id`, `master_ticket`, `zone_id`.
- Symbol, timeframe, direction, score, risk, spread, news status.
- Entry block reasons and exact gate that rejected the setup.
- MT5 order and follower order results, including retries and latency.
- Connection state, last closed bar timestamp, model version, and engine mode.

Persist operational metrics to Supabase and/or a local metrics endpoint:

- MT5 connection state and last heartbeat age.
- Last M5/M15/.../MN1 closed bar time.
- Count of active Major/Weaker zones and candidate setups.
- Score distribution and rejection reasons.
- Master order latency and fill quality.
- Follower mirroring success rate, skipped accounts, and reconciliation drift.
- Daily PnL, open risk, drawdown, and news-lock duration.

### 12.5 Emergency Controls

Provide an authenticated emergency path that:

1. Immediately stops accepting new setups.
2. Cancels pending Master orders.
3. Optionally closes follower positions according to policy and verifies results.
4. Optionally closes Master positions with explicit confirmation.
5. Writes an incident record to Supabase and notifies operators.

Emergency actions must be audited with the operator identity, timestamp, reason, and resulting tickets.

---

## 13. Testing, Backtesting, and Go-Live Checklist

### 13.1 Automated Tests

```powershell
pytest -q
```

Required test coverage:

- M5-to-higher-timeframe aggregation and timezone/session-boundary alignment.
- OHLC validation, duplicate removal, missing-bar handling, and Parquet round-trips.
- Major vs. Weaker zone classification boundaries and lifecycle transitions.
- Look-ahead prevention: a candidate at time `t` cannot see a confirmation after `t`.
- Liquidity Sweep, reclaim, MSS, and FVG detection for long and short cases.
- News blackout logic, stale-feed fail-closed behavior, and timezone normalization.
- Scorer feature-schema validation, calibration, threshold behavior, and fallback blocking.
- Master-to-follower volume normalization, lot-step rounding, margin caps, partial fills, retries, idempotency, and reconciliation.
- Narrator payload validation and deterministic fallback.
- Global risk limits and emergency stop behavior in paper/demo mode.

### 13.2 Backtest Release Gate

Do not promote a model or rule set unless:

- All 8 timeframes and 20-year coverage checks pass (or documented broker-limited coverage is approved).
- Walk-forward out-of-sample results are positive after spread, commission, slippage, and swap assumptions.
- Score buckets are reasonably calibrated and monotonic in expectancy.
- Major zones materially outperform Weaker zones as primary entries.
- Results remain acceptable under stress assumptions for spread, slippage, and latency.
- News locking reduces high-impact-event losses without destroying overall edge.

### 13.3 Go-Live Checklist

- [ ] Root `README.md` for the existing chat backend remains untouched and separate.
- [ ] Master MT5 account, server, symbol suffix, and terminal path are verified.
- [ ] Demo account has been tested end-to-end before real funds.
- [ ] 20-year M5 history is pulled and actual coverage is documented.
- [ ] All 8 timeframes exist as Parquet and resampled bars match MT5 native samples.
- [ ] Major and Weaker zone catalogs pass look-ahead and lifecycle audits.
- [ ] ML scorer is trained on chronological walk-forward splits and calibrated.
- [ ] Globar news gate blocks entries during high-impact events and stale-feed conditions.
- [ ] Narrator messages publish to Globar and fall back safely when the LLM is unavailable.
- [ ] Master-to-follower fan-out is tested for volume normalization, partial fills, rejections, and reconnects.
- [ ] Follower account registry, consent, broker permissions, and regulatory requirements are reviewed.
- [ ] Emergency stop, daily loss limit, spread filter, and reconciliation are tested in demo.
- [ ] Secrets are stored in environment variables or a secret vault, not in source control.
- [ ] Paper mode and demo mode have run through full trading sessions without duplicate orders.
- [ ] Rollout plan is defined: 1 follower, then 10, then 50, then up to 200.

---

## 14. Security and Risk Controls

### Security

- Never commit `.env`, MT5 passwords, broker tokens, Supabase service-role keys, LLM keys, or follower credentials.
- Keep `SUPABASE_SERVICE_ROLE_KEY` strictly on the backend; enable RLS on all user-facing tables.
- Encrypt stored follower credentials and use a broker-approved credential workflow.
- Sign webhooks with HMAC and verify timestamps/nonces to prevent replay.
- Redact account numbers, passwords, keys, and tokens from logs and error messages.
- Restrict Windows filesystem permissions for `.env`, Parquet data, model artifacts, and logs to the service account.
- Use least-privilege broker accounts and separate demo/live credentials.
- Keep an immutable audit trail for signals, blocks, orders, follower copies, and narrator messages.
- Back up Parquet catalogs, model artifacts, configuration hashes, and Supabase schemas securely.

### Trading and Operational Risk

- Automated trading can lose money. Backtest results do not guarantee future performance.
- Never deploy a model or rule change directly to live trading without demo/paper validation.
- Copying trades to other accounts requires broker permission, client consent, and compliance with applicable regulations in the operating jurisdiction.
- The engine must fail closed on stale market data, stale news, missing model artifacts, broker errors, or reconciliation drift.
- Keep hard risk limits independent from the ML score and LLM narrator.

---

## 15. Troubleshooting

| Symptom | Likely Cause | Resolution |
|---|---|---|
| `mt5.initialize()` returns `False` | MT5 not installed, path wrong, terminal not logged in, or 32-bit Python | Use 64-bit Python, set `MT5_TERMINAL_PATH`, open MT5 and log in, check `mt5.last_error()` |
| Symbol not found | Broker suffix differs, e.g. `XAUUSD.a` | Add symbol to Market Watch and set `MT5_SYMBOL_SUFFIX` or the full `MT5_SYMBOL` |
| Empty or short history | Broker limits M5 history depth or terminal chart max bars is too low | Increase max bars, download history in MT5, confirm broker depth, inspect pull manifest |
| Resampled D1/W1 differs from MT5 | Timezone or session rollover mismatch | Set `MT5_SERVER_TZ` and `SESSION_ROLLOVER`; compare rolling native MT5 bars |
| `High impact news` blocks every entry | Event parser mapping impact incorrectly or timezone offset wrong | Normalize all news timestamps to UTC and inspect `news_min_impact` and blackout windows |
| Supabase `401` / `403` | Wrong key, missing env var, or RLS blocking service account | Verify `SUPABASE_URL` and service-role key on the backend; check RLS policies |
| Model load fails | Feature schema hash mismatch or missing calibrator | Retrain/export all artifacts together; verify `MODEL_PATH`, `MODEL_SCHEMA_PATH`, and metadata |
| Follower volume rejected | Below min, above max, wrong lot step, or insufficient margin | Inspect normalized volume and broker symbol spec; update follower limits |
| Duplicate follower orders | Retry without idempotency lookup | Ensure `master_ticket:event_type:revision` is persisted before dispatch and checked before retry |
| Orphan follower positions | Missed close event or follower disconnected | Run `python main.py reconcile`; inspect `copy_executions` and broker logs |
| News feed stale after outage | Feed connector did not resume or event timestamps are in the past | Check connector health; engine must remain fail-closed until feed freshness recovers |
| High memory during research | Loading full 20-year dataset at once | Process by year partition, use `polars.scan_parquet`, and select only required columns |

---

## Quick Reference

**Primary symbol:** `XAU/USD`  
**Timeframes:** `M5`, `M15`, `M30`, `1H`, `4H`, `Daily (D1)`, `Weekly (W1)`, `Monthly (MN1)`  
**Historical depth:** 20 years  
**Market-data storage:** Apache Parquet (`.parquet`) only  
**Entry chain:** Major zone -> Liquidity Sweep (M15/M5) -> MSS -> FVG -> ML score -> News/risk gate -> Master execution -> 200 follower accounts -> Globar alert  
**Live host:** Windows, 24/5, one Master MT5 terminal  
**Globar:** Supabase + messaging feed + news module + signed webhooks + LLM narrator
