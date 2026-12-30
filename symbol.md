# Symbol tab — requirements and implementation

The **Symbol tab** of the MangalView dashboard lets you type any symbol (e.g. `RELIANCE`, `NSE:NIFTY`, `OANDA:XAUUSD`, `BINANCE:BTCUSDT`), press **Analyse**, and then run a long list of deterministic analyses on it, each with Entry / SL / TP where it makes sense, plus paper-trading robots that act on those analyses. This file records what was asked for and how each piece is built, so it can be maintained or extended without re-reading the whole code base.

- **Code:** everything lives in [scripts/nifty_chart.py](scripts/nifty_chart.py) (Flask app; the dashboard HTML/JS is an inline string in the same file).
- **Style of every analysis:** no AI call at run time — rule-based / statistical models, a verdict, numbers, and plain-English commentary. All of it is educational; none is financial advice.
- **Status note:** sections marked *(summary)* describe analyses that were built before the requirements log below and are described from their code headers; sections marked *(detailed)* were built in the sessions this document tracks and are documented in full.

---

## 1. Architecture

### 1.1 Request pattern
Every analysis follows the same shape:

| Layer | Convention |
|---|---|
| Endpoint | `GET /api/dashboard/<name>?tv=<TV symbol>` (login required; `tv` must match `_DASH_TV_SYM_RE`). Some take `tf`, `exp`, `iv`, or capital/risk parameters. |
| Compute | `_dash_<name>(tv, ...)` returns a dict (or `{'error': ...}` / `None`). Heavy models run in a `ThreadPoolExecutor`. |
| Response | `{'success': True, 'tvSymbol': tv, ...}`; errors are `{'success': False, 'error': ...}` with 400 (bad input), 502 (no data) or 500. |
| UI | A button in the Symbol tab → `runExtra(kind, btn)` → `fetch` → `renderX(d)` string builder. Helpers: `sbox`, `n2`, `esc`, `commentsHtml`, `planCards`. |
| Commentary | `comments` = list of `{title, text}` blocks (Verdict, reasoning, Entry/SL/TP, Risks, Method…). |

To add a new analysis: write `_dash_x`, add the route, add the button + `<div id="mvXOut">`, add the `kind` to the five maps in `runExtra` (output id, loading text, endpoint, renderer) and to the button list, and add the output id to the "clear on Analyse" list.

### 1.2 Data sources
- **Candles:** TradingView websocket via `_dash_candles(tv, tf)` (cached 60 s, about 300 bars per timeframe; timeframes `1m 5m 15m 30m 1h 1d`). `_dash_candles_all(tv)` fetches the five analysis timeframes `1d 1h 30m 15m 5m` in parallel.
- **NSE/BSE timestamps** are IST-as-UTC (true epoch + 19800 s). Anything comparing bar time with the wall clock must add 19800 for those symbols; chart labels use UTC formatting so they show IST.
- **Index volume:** NIFTY / BANKNIFTY spot has no real volume, so volume-based models read the front-month future (`NSE:NIFTY1!`).
- **Option chain:** `_oc_load(tv, which)` (NSE public chain, else Zerodha/Kite). **NSE and Zerodha are not reachable from the development environment**, so every live-chain code path has only been tested with synthetic chains. Where no chain exists, models fall back to Black-Scholes prices (`_ob_synth_chain`, or an expiry-specific chain in Gamma Blast) and say so on screen.
- **Black-Scholes helpers:** `_bs_price`, `_bs_delta`, `_gx_gamma`, `_bs_iv_from_price`, `_oc_dte`.
- **India VIX** (`NSE:INDIAVIX`) feeds implied-vol estimates for index options.

### 1.3 Persistence (all git-ignored)
`oi_history.json` (OI snapshots), `paper_trades.json` (Nifty-options robot), `paper_trades_cx.json` (stocks / crypto / 5m robots), plus `.tmp` files used for atomic writes.

### 1.4 Verification approach used so far
`python -m py_compile`; throw-away scripts that monkeypatch candles / clock / model outputs; Flask `test_client` calls with a session `user_id`; Node harnesses that `eval` the renderer functions extracted from the Python source and check for `undefined` / `NaN`; headless Edge screenshots of the generated SVG for the chart features; `pdftotext` for the PDF. The browser UI has not been click-tested end to end, and no robot has been run through a live market session.

---

## 2. Button catalogue

| Button | Endpoint | Compute function | Section |
|---|---|---|---|
| Analyse (multi-timeframe) | `/analyse` | `_dash_tf_analysis`, `_dash_dsse` | 3.1 |
| Quant | `/quant` | `_dash_quant_tf`, `_dash_quant_bias` | 3.2 |
| Predictive | `/predict` | `_dash_predict_tf` | 3.3 |
| Overall analysis | `/overall` | `_dash_overall` | 3.4 |
| Identify algorithm | `/algo` | `_dash_identify_algo` | 3.5 |
| Sentiment | `/sentiment` | `_dash_sentiment` | 3.6 |
| Order flow | `/orderflow` | `_dash_orderflow`, `_dash_orderflow_tf` | 6.1 |
| Orderflow chart | `/ofchart` | `_dash_ofchart` | 6.2 |
| Trade plan | `/tradeplan` | `_dash_tradeplan` | 3.7 |
| Backtest / S-R map / Relative strength | `/backtest` `/srmap` `/relstrength` | `_dash_backtest` … | 3.8 |
| Monte-Carlo / Vol forecast / Seasonality / Patterns / Gaps | `/mcone` `/volforecast` `/seasonality` `/patterns` `/gaps` | … | 3.9 |
| Gamma scalping | `/gammascalp` | `_dash_gammascalp` | 4.1 |
| Option chain | `/optionchain` | `_oc_analyse` | 4.2 |
| Event calendar / IV surface / OI build-up flow | `/events` `/ivsurface` `/oiflow` | … | 4.3 |
| Market profile & volume flow | `/mprofile` | `_dash_mprofile` | 6.3 |
| GEX | `/gex` | `_dash_gex` | 4.4 |
| Options buying | `/optbuy` | `_dash_optbuy` | 5 |
| Volume-Price | `/volprice` | `_dash_volprice` | 6.4 |
| IVB | `/ivb` | `_dash_ivb` | 6.5 |
| Footprint | `/footprint` | `_dash_footprint` | 6.6 |
| Gamma Blast | `/gammablast` | `_dash_gammablast` | 4.5 |
| Multi Model / 5m Multi Model | `/multimodel` | `_dash_multimodel` | 7 |
| Manipulation detector / Arbitrage & market making | `/manipulation` `/arbitrage` | … | 4.6 |
| Scalping / High frequency / Position size | `/scalping` `/hft` `/possize` | … | 3.10 |
| Paper trade (INR) / (USD) | `/cxtrade/*`, `/papertrade/*` | `_cx_*`, `_pt_*` | 8.1–8.2 |
| Paper trade 5m (INR) / (USD) | `/m5trade/*` | `_m5_*` | 8.3 |
| All analysis | (calls every endpoint above) | `runAll` in the page JS | 7.1 |
| Download PDF | `/report` | `_dash_report_pdf` | 9 |

---

## 3. Core, research and utility analyses *(summary)*

### 3.1 Multi-timeframe analysis
`_dash_tf_analysis(tv, tf)` per timeframe: trend vs SMA20, swing-fractal support / resistance, SuperTrend(10,3), EMA 5/13 cross, a volume-delta order-flow proxy, RSI / ADX / SMA50 / SMA200 and the TradingView technical rating (with local fallbacks), VWAP (session VWAP intraday, rolling 20-bar on 1d) and ATR(14). `_dash_dsse` turns those reads into a Direction / Structure / Setup / Entry plan.

### 3.2 Quant
`_dash_quant_tf`: log-price trend (slope × R²), return drift t-stat, Hurst exponent, lag-1 autocorrelation, z-score vs the 20-bar mean, Bollinger %B and bandwidth percentile, skew / kurtosis, VaR / CVaR. `_dash_quant_bias` blends timeframes (1d .35, 1h .25, 30m .15, 15m .15, 5m .10): bullish/bearish/neutral with conviction; positioning vs the mean is read as momentum, or as a fade when Hurst < 0.45.

### 3.3 Predictive
`_dash_predict_tf`: five binary features per bar (EMA5>EMA13, RSI>50, close>SMA20, 3-bar momentum, SuperTrend), P(next bar up | state) learned **walk-forward** with shrinkage, reported together with its own out-of-sample hit-rate against a naive baseline and a HIGH / MEDIUM / LOW reliability label (LOW when there is no proven edge).

### 3.4 Overall analysis
`_dash_overall` fuses multi-timeframe (45%), quant (20%) and predictive (35%) into one bias, conviction and a trade plan (volatility-scaled stop, TP1 1.5R, TP2 3R). A call needs at least two of the three components to agree.

### 3.5 Identify algorithm
Infers which kind of algorithmic behaviour is visible from price/volume footprints (trend-following, mean-reversion, breakout, range / market-making, compression, liquidity sweep, exhaustion…), with *what / expect / playbook / risk* text for each. It cannot see real order flow — it is an inference.

### 3.6 Sentiment
`_dash_sentiment`: ratings / technical votes per timeframe (weights 1d .30, 1h .25, others .15), news and volatility context (India-specific inputs for NSE/BSE/MCX symbols).

### 3.7 Trade plan
`_dash_tradeplan` fuses Overall, Identify-algorithm, Sentiment and Order flow into one actionable Entry / SL / TP plan.

### 3.8 Backtest, S/R map, Relative strength
- Backtest replays the trade-plan logic on historical candles per timeframe (assumed cost 0.03 % per side, time stop 40 bars).
- S/R map: support / resistance levels map for the symbol.
- Relative strength: the symbol against benchmarks.

### 3.9 Monte-Carlo cone, Vol forecast, Seasonality, Patterns, Gaps
- Monte-Carlo: simulated price paths (3,000) for an intraday (24 hourly bars) and a swing (20 daily bars) horizon, optionally conditioned on the current plan.
- Vol forecast: GARCH-type daily and hourly volatility forecasts.
- Seasonality: calendar seasonality of returns (uses daily and hourly candles).
- Patterns: candlestick and chart patterns per timeframe.
- Gaps: gap and overnight analysis on daily candles.

### 3.10 Scalping, High-frequency, Position size
- Scalping (5m): setups with a built-in backtest (time stop 12 bars).
- High-frequency (1m): micro-structure measures and fee-aware edge (default 1 bp).
- Position size: capital, risk %, margin %, lot size and plan source (trade plan / scalping / HFT) → units, risk and cost.

---

## 4. Derivatives analyses

### 4.1 Gamma scalping *(summary)*
`_dash_gammascalp`: simulates a delta-hedged long ATM straddle (500 bootstrapped hourly-return paths), compares GARCH-forecast realised vol with implied vol (live chain, user-supplied, or modelled at 1.10 × 20-day realised), tests hedge thresholds, and returns an ENTER / MARGINAL / AVOID decision, break-even IV, a hedge ladder and the SL/TP pair with the best simulated expectancy.

### 4.2 Option chain *(summary)*
`_oc_analyse`: OI walls, PCR, max pain, IV skew, bias score and Entry / SL / TP plans from the walls (±`_OC_WINDOW` = 15 strikes around ATM).

### 4.3 Event calendar, IV surface, OI build-up flow *(summary)*
- Events: RBI, FOMC, Budget, bank results etc. with an event-risk class per symbol.
- IV surface: several expiries, event vol.
- OI build-up flow (`_dash_oiflow`): long build-up / short build-up / short covering / long unwinding from option-chain OI snapshots stored in `oi_history.json`; needs a few snapshots before it is "ready".

### 4.4 GEX — dealer gamma exposure *(detailed)*
`_dash_gex`: Black-Scholes gamma per strike × OI × lot, assuming dealers are long calls and short puts → net GEX per +1 % move, gamma-flip level, regime (positive = pinning / mean-reverting, negative = trend-amplifying), call and put walls. NSE reports OI in lots, Zerodha in units (`hasChg` decides the multiplier). Requires a live chain.

### 4.5 Gamma Blast *(detailed)*
**Requirement:** "show Gamma blast analysis" — the expiry-week phenomenon where cheap OTM options multiply several-fold on a fast move.

`_dash_gammablast(tv)` (NSE/BSE F&O symbols only):
1. **Chain:** live chain if reachable, otherwise a theoretical chain priced at ATM IV (India VIX for indices, else 1.1 × realised) for an assumed expiry (`_gb_expiry`: Nifty = Tuesday weekly, Sensex = Thursday weekly, others = monthly).
2. **Gamma profile:** gamma × spot × 1 % per strike; ATM gamma now vs 4 days earlier (amplification).
3. **Blast table:** OTM strikes 1–4 each side repriced (IV held, 1 hour elapsed) after 0.5 / 1 / 1.5 / 2 % moves → premium multiples; the underlying level needed for 2× and 3× (`_gb_need_move`, bisection).
4. **Blast score (0–100)**, weighted factors: time to expiry (1.8), premium leverage on a 1 % move (1.5), stored energy = today's range used vs implied daily move (1.2), realised vs implied movement (1.0), distance to a trigger (1.0), trend lean (0.8). Grade HIGH ≥ 70, MODERATE ≥ 50, else LOW. Phase: NOT EXPIRY WEEK (> 4.5 days), BLAST UNDER WAY / SPENT, PRE-BLAST (≥ 65), WATCH (≥ 50), LOW.
5. **Triggers:** nearest of first-hour high/low, previous-day high/low and (live) the largest-OI strikes.
6. **Plans:** conditional call above / put below the trigger; strike chosen among the 3 nearest OTM-to-trigger strikes for best repricing on a 1 % move; entry = BS premium at the trigger, SL −50 %, TP1 2×, TP2 3.5×, with the index levels those need.
7. **UI:** score header, stat boxes, gamma-by-strike bars with spot / trigger lines, factor table, plan cards, OTM multiples table, commentary.

*Limits:* theoretical premiums without a live chain; OI walls / gamma flip only with a live chain; Black-Scholes ignores skew shift and spread; most blast attempts expire worthless.

### 4.6 Manipulation detector and Arbitrage & market making *(summary)*
- Manipulation: scans sessions for pump-and-dump footprints.
- Arbitrage: basis vs cost-of-carry, put-call parity, proxy-basket gap (index heavyweights, `_IDX_WEIGHTS`) and market-making edge.

---

## 5. Options buying *(detailed)*

**Requirement:** "analyse various models and suggest which option to buy — strike, Entry, SL, TP and detailed reasons", also in the PDF.

`_dash_optbuy(tv, which=0, pre=None)` → grade, side (CE/PE), exact contract, premium plan, spreads, commentary.

**Direction models** (score −1…+1, missing models dropped and weights renormalised):

| Model | Weight |
|---|---|
| Multi-timeframe (`_dash_overall`, score/0.6) | 2.0 |
| Trend alignment (EMA 9 vs 21 on 15m/1h/1d; .25/.40/.35) | 1.5 |
| Option chain (`_oc_analyse` × 1.5) — live chain only | 1.5 |
| Market profile & volume flow (× 1.5) | 1.2 |
| Momentum (10-day z-score, 1h RSI) | 1.0 |
| OI build-up flow — only when status = ready | 1.0 |
| Day-range structure (vs previous-day high/low) | 0.8 |
| Dealer gamma lean (spot vs gamma flip) | 0.5 |

`S` = weighted average; *agreement* = share of weight (among |score| ≥ 0.1) with the same sign; *conviction* = |S|.

**Buy-suitability (0–100)**, weights in brackets: IV vs 20-day realised vol (2.0), India VIX percentile (1.0), gamma regime (1.5), trend efficiency (1.5), event risk (1.0), time to expiry (1.0), break-even vs expected move (1.5).

**Grades:** STRONG BUY (conviction ≥ 0.40, agreement ≥ 0.70, suitability ≥ 60) · BUY (≥ 0.25 / 0.60 / 45) · EXPENSIVE – PREFER A SPREAD (same direction thresholds, suitability < 45) · WAIT FOR TRIGGER (conviction ≥ 0.15) · NO TRADE.

**Contract choice** (`_ob_pick`): delta fit .22, reward:risk .22, decay over the hold .18, break-even distance .18, liquidity .10, IV vs ATM .10. Premium SL is floored at 0.55 × entry; TPs come from Black-Scholes repricing at the underlying TP levels; a debit-spread alternative and an opposite-side conditional contract are shown. Without a live chain a theoretical chain is used (`_ob_synth_chain`).

---

## 6. Order-flow and volume analyses

### 6.1 Order flow table *(detailed for the columns added)*
`_dash_orderflow_tf(candles, tf)` per timeframe. Delta is **estimated** from candle shape: `volume × ((close−low) − (high−close)) / range`. Columns: Delta %, Control, Last bar Δ %, CVD (20 bars), Divergence, Volume ×, Absorb ▲/▼, Imbalance B/S, **Order flow pattern**, **Exhaustion / reversal point**, POC, VAL–VAH, **LVN**, **HVN**, VWAP, Price location.

- **Volume profile:** 24 buckets over the last 100 bars; POC = busiest bucket; value area expands from the POC until it holds 70 % of volume.
- **HVN / LVN:** HVN = local peak ≥ 1.25 × mean bucket (excluding the POC). LVN = a local trough (not within 2 buckets of the edge) at most 0.88 × the lower of the two busier flanks and ≤ 1.05 × the mean; if none, the thinnest interior bucket when ≤ 0.9 × mean. The three nearest to price are returned. (Earlier, a stricter ≤ 0.6 × mean rule produced no LVN on many profiles.)
- **Order-flow pattern** (most specific first): exhaustion → bearish / bullish delta divergence → buy / sell absorption → buy / sell imbalance → "buyers driving the rally" / "sellers driving the decline" → balanced rotation.
- **Exhaustion / reversal point:** price in the top (or bottom) 20 % of the 30-bar range **and** at least two of: delta divergence, absorption at the extreme, volume climax (≥ 1.8×) with a rejection wick, last-bar delta against the move, CVD not confirming. Reversal level = high/low of the last 5 bars. Verified on synthetic candles in both directions; it rarely fires on live data.
- `_dash_orderflow(tv)` blends the timeframes (1d .15, 1h .25, 30m .15, 15m .25, 5m .20) into a control read, divergences, absorption, a volume-profile trade setup and commentary.

### 6.2 Orderflow chart *(detailed)*
**Requirement:** "show orderflow chart for the symbol, marking LVN, LVH, VAL, VAH, POC, VWAP etc." (*LVH* was read as HVN.)

`_dash_ofchart(tv, tf)` (timeframe dropdown 5m default / 15m / 30m / 1h / 1d): last 100 candles, per-bar delta, CVD, VWAP series (session-reset intraday, rolling 20 bars on 1d), profile buckets and levels from `_dash_orderflow_tf`. `renderOfc` draws an inline SVG: candles, volume profile on the right (POC orange, value area blue), POC / VAH / VAL / HVN (green) / LVN (red) lines, shaded value area, VWAP line, last-price line, exhaustion marker, delta histogram, CVD line, time axis (IST for NSE/BSE, UTC otherwise).

### 6.3 Market profile & volume flow *(detailed)*
`_dash_mprofile`: composite and per-session profiles (5 sessions of 5m bars, composite of 15m bars), value migration vs previous session, open location and the 80 % rule, initial balance and day type, estimated delta / CVD with divergence, absorption / climax events, whether delta has predictive value on this symbol, futures basis vs cost of carry and futures OI flow (NSE). Output: bias + score, plans (acceptance above/below value, failed break, 80 % rule, value rotation), commentary.

### 6.4 Volume-Price *(detailed)*
**Requirement:** long unwinding / long build-up / short build-up / short covering for 1d, 1h, 30m, 15m, 5m in a table, from volume and price.

`_dash_volprice`: for each timeframe the **last completed bar** (the forming bar is dropped — its volume is incomplete) and the **last 5 bars** are classified against the 20 bars before them: price up + volume ≥ average → LONG BUILDUP; price down + volume up → SHORT BUILDUP; price down + volume down → LONG UNWINDING; price up + volume down → SHORT COVERING. Strength STRONG = move ≥ 1 ATR with volume ≥ 1.5× (or ≤ 0.67×), WEAK if move < 0.3 ATR or volume deviation < 1.1×. Timeframe weights 1d .15, 1h .25, 30m/15m/5m .20; each timeframe uses 0.4 × bar + 0.6 × 5-bar. **Caveat:** true build-up / unwinding is defined with open interest; this uses volume as the participation measure (NIFTY/BANKNIFTY read the futures).

### 6.5 IVB — Initial Balance *(detailed)*
**Requirement:** "IVB button — show IVB chart and analysis." *IVB was interpreted as the Initial Balance (first-hour range)* — confirm if something else was meant.

`_dash_ivb`: today's 5m session (NSE: IST day; others: UTC day), IB = first 60 minutes. Outputs IB high / low / mid / range and % of price, size class vs recent sessions (narrow < 0.75×, wide > 1.3×), first break time and side, extensions of 0.5 / 1 / 1.5 / 2 × the range, day-range multiple, state (forming, inside, broke up/down, holding / failed, both sides = rotational day), bias score; history table from 15m bars (about 10 sessions for NSE, only 2–3 for 24-hour markets): share of sessions that broke high / low / both / neither and how often a break reached 1×. Plans: breakout above/below with SL at the IB midpoint, TP1 = 1×, TP2 = 2× the range; continuation plans when already broken and holding; none when both edges are taken. Chart: session candles, shaded IB box, IBH / IBL / mid, extension lines, previous-session IB, last price.

### 6.6 Footprint *(detailed)*
**Requirement:** "show big Footprint chart and detailed analysis."

`_dash_footprint(tv, tf)` (bar size 5m default / 1m / 15m / 1h). **A true footprint needs tick data with trade side, which the feed does not provide, so this is an estimate:** each lower-timeframe candle's volume (1m for 5m, 5m for 15m, 15m for 1h; the bar itself for 1m) is spread over the price levels it touched, buy volume weighted toward the high and sell toward the low, with the buy share taken from the close location; each bar is rescaled to its reported volume. 24 bars, about 34 price rows (`_vp_nice` tick).
- **Imbalances:** buy at price P if ask(P) ≥ 3 × bid(P−1); sell if bid(P) ≥ 3 × ask(P+1); cells below 0.5 × the average cell volume are ignored. 3+ consecutive same-side levels = **stacked imbalance**.
- **Analysis:** control and net delta, last-bar read, stacked imbalances, three heaviest cells, per-bar POC migration, delta divergence, absorption bars, plans from retests of stacked zones (stop 0.3 ATR beyond the zone, TP1 1.6R, TP2 3R), and an explicit accuracy warning.
- **UI:** scrollable SVG with `sell × buy` numbers per cell, imbalance tints, dashed stack boxes, orange POC outline per bar, left-edge candles, delta / volume / time rows, window POC / VAH / VAL / LAST lines and a window profile.

---

## 7. Multi Model *(detailed)*
**Requirement:** a table with Time frame, Order flow, Market profile & volume flow, Volume-Price, Multi time frame, Quant, Overall, Options buying, Gamma scalping, GEX, Entry, SL, TP and Confidence score; plus a **5m Multi Model** button that repeats every 5 minutes, keeps earlier results, and stops when pressed again.

**Update - Run Multi Model + IVB column:** a **Run Multi Model** button with a timeframe selector (1m, 3m, 5m, 15m, 30m, 1h, 1d) runs the same Multi Model analysis on that single timeframe and repeats every bar (1d: hourly), keeping up to 200 results; pressing it again stops it, changing the timeframe while running restarts with a fresh history. The **5m Multi Model** button is unchanged. A new **IVB** column (Initial Balance score from `_dash_ivb`, weight 0.8) sits after Volume-Price; it is symbol-wide, so it appears in single-timeframe rows and in the ALL row. 1m / 3m use extra candle fetches and the same Volume-Price / Quant maths.

`_dash_multimodel(tv, tfs)`:
- **Per-timeframe models** (rows 1d, 1h, 30m, 15m, 5m): Order flow (delta % / 25 + divergence ±0.3 + absorption/imbalance), Volume-Price, Multi-timeframe (SuperTrend, EMA cross, trend, technical rating), Quant (`perTf`/0.5).
- **Symbol-wide models** (shown in the ALL row, and feeding every row): Market profile (× 1.5), Overall (/0.6), Options buying (dirScore × 1.5; F&O only), GEX lean (below flip −0.5, above +0.3), Gamma scalping (decision text only, not directional). Gamma scalping is cached 15 minutes.
- **Composite weights:** Overall 2.0, Multi-timeframe 1.5, Market profile 1.2, Order flow / Volume-Price / Quant / Options buying 1.0, GEX 0.5. Signal BUY / SELL needs |score| ≥ 0.15 and ≥ 60 % of the weight agreeing, else WAIT. Entry = last close, SL = 1.5 × ATR of that timeframe, TP1 = 1.5R, TP2 = 3R. Confidence = `100 × min(1, |score|/0.5) × agreement`.
- **ALL row:** timeframe composites blended (1d .15, 1h .25, others .20); plan from Overall when it agrees, else 1h ATR.
- **5m mode** (`tf=5m`): one row that contains every column. The browser re-runs it every 300 s, prepends rows (max 200), keeps them per symbol, stops on a second click or a symbol change.

---

### 7.1 All analysis *(detailed)*
**Requirement:** an **All analysis** button that does every analysis and shows detailed results.

Browser-side orchestrator `runAll`: calls 33 endpoints (everything except Position size, which needs capital) four at a time, and fills one collapsible `<details>` section per analysis using the existing renderers, grouped as Overall view and trade plan / Order flow and volume / Options and derivatives / Research / Short-term and market structure. A section whose analysis is unavailable (for example Options buying on a non-F&O symbol) shows "not available" with the reason; one failing section does not stop the rest. When all are done a **Summary** box shows bullish / bearish / neutral counts, the Multi Model all-timeframes signal with Entry / SL / TP, a coloured chip per headline read, and a "Download PDF" shortcut. Uses the current dropdown choices for option-chain expiry, Orderflow-chart timeframe and Footprint bar size.

## 8. Paper-trading robots *(detailed)*
All are **simulated** money; profit is not guaranteed and there is no backtest of their profitability — judge them over weeks and dozens of trades.

### 8.1 Nifty options robot (`_PT`)
Driven by the Options-buying analysis on `NSE:NIFTY`. Entry: BUY / STRONG BUY, suitability ≥ 50, premium R:R ≥ 1.0, same side confirmed on two scans within 15 min, entries 09:25–14:45 IST. Sizing: lots = ⌊2 % of equity ÷ per-lot risk⌋ (1 lot allowed if per-lot risk ≤ 5 %), ≤ 60 % of cash. Exits: premium stop, underlying stop, TP2, TP1 (half sold, stop to cost, 40 % give-back trail), time stop, 15:15 square-off. Daily loss halt 3 %, max 4 trades a day, 20-minute cooldown after a loss. Costs: ₹20 per order, STT 0.1 % on sells, exchange charges 0.035 %, 0.5 % slippage. Premiums come from the live chain, else the Black-Scholes model.

### 8.2 Stocks / crypto / gold / oil robot (`_CX`)
Models from `_dash_spotscan`: Multi-timeframe 2.0, Trend 1.5, Market profile 1.2, Momentum 1.0, Order flow 1.0, Day-range 0.8, Scalping 0.8; suitability from trend efficiency, costs vs stop, volatility and market-open checks. Plan: 1h swing / ATR stop, TP1 1.6R, TP2 3R. Risk 1 % per trade, per-position cap 1× equity (2× total), 3 positions, one per correlated cluster, 8 trades a day, 3 % daily loss halt, signals confirmed on two scans (≤ 20 min), 30-minute cooldown per symbol after a loss, time stops (8 h no progress, 24 h maximum), reversal exit.
- **Two buttons (the single button was confusing):** **Paper trade (INR)** = Nifty options sleeve (50 %) + NSE stocks sleeve (50 %; Reliance, HDFC Bank, ICICI Bank, SBI, Infosys, TCS, ITC; entries 09:30–14:45, square-off 15:15 IST; capital ≥ ₹10,000, the options sleeve realistically needs about ₹1 lakh). **Paper trade (USD)** = Bitcoin, Ethereum, gold, WTI oil (capital ≥ $100).
- Fees (fee, slippage per side): crypto 0.05 % / 0.03 %, metals 0.02 % / 0.02 %, energy 0.03 % / 0.03 %, stocks 0.04 % / 0.03 % plus 0.025 % STT on the sell leg; index 0.02 % / 0.02 % + 0.0125 % STT; other 0.03 % / 0.02 %.

### 8.3 5m robots (`_m5_*`) — Paper trade 5m (INR) / (USD)
**Requirement:** start 5m Multi Model, click a 5m paper-trade button; it trades on the 5m Multi Model signal, Entry, SL, TP and shows position, P&L etc.
- One symbol per account (the symbol analysed). INR button accepts only NSE/BSE symbols, USD only non-NSE/BSE; MCX is rejected. Index symbols trade in lots (NIFTY 75 etc.): the start call checks that one lot fits within the 3× position cap and returns the minimum capital (about ₹6.4 lakh for one Nifty lot at current levels). Nifty is simulated as the underlying — no futures margin or funding.
- Every 5 minutes the engine calls `_dash_multimodel(tv, ['5m'])`. **Entry:** side BUY/SELL, confidence ≥ 60, agreement ≥ 70 %, latest 5m bar ≤ 25 minutes old, INR entries 09:30–14:45, not halted, ≤ 10 trades a day, no active cooldown. **Sizing:** risk 1 % of equity, position value ≤ 3× equity. **Levels:** the model's SL / TP1 / TP2. **Exits:** stop, TP2, TP1 (half sold, stop to cost, then ATR trail), opposite signal with confidence ≥ 60 while open P&L < 0.5R, 2-hour no-progress stop, 8-hour maximum, 15:15 IST square-off (INR). 3 % daily loss halt, 15-minute cooldown after a loss.
- It reuses the `_CX` position / close / manage / view code (state key `M5INR:<uid>` / `M5USD:<uid>`, saved in `paper_trades_cx.json`) with a per-account `cfg` override. It runs on the server and keeps trading if the page is closed; the 5m Multi Model table on the page needs the page open (the two compute the same thing independently). Starting it switches on the page's 5m Multi Model automatically.

**Run Multi Model robots (INR / USD):** two more buttons, *Run Multi Model robot (INR)* and *(USD)*, run the same paper-trading engine on the Run Multi Model signal of the timeframe chosen in the selector next to the **Run Multi Model** button (1m, 3m, 5m, 15m, 30m, 1h, 1d), read when Start is pressed. Endpoints `/api/dashboard/mrtrade/{status,start,stop}?profile=INR|USD` (state key `MRINR:<uid>` / `MRUSD:<uid>`, so they run independently of the 5m robots). Same entry rules and risk limits as the 5m robot; the scan interval is one bar (1d: hourly), the feed-freshness limit is 5 bars and the time stops scale with the bar (`_rb_cfg`). Stops and targets are still watched on 5m candles. Start also switches on the Run Multi Model table.
- Endpoints: `/api/dashboard/m5trade/{status,start,stop}?profile=INR|USD`.

---

## 9. PDF report
`/api/dashboard/report?tv=…` (`_dash_report_pdf`) runs the analyses and writes one PDF with a dependency-free PDF 1.4 writer (Helvetica / Courier, WinAnsi; non-Latin symbols are transliterated, `₹` becomes `Rs`). Sections include the earlier analyses, Market profile & volume flow, GEX and **27. Options buying** (verdict, key figures, direction-model and suitability tables, contract ranking, plan, spreads, commentary). Sections 28–32 add **Volume-Price, Multi Model, IVB, Footprint (5m) and Gamma Blast**, and section 8 (Order flow) gained the pattern / exhaustion / LVN / HVN table. The PDF is text and tables only — the SVG charts (Orderflow chart, IVB, Footprint, Gamma Blast) are not drawn in it. Generation takes roughly 10–20 s (it runs every analysis); the endpoint returns `application/pdf` with a dated file name and the page downloads it as a blob.

---

## 10. Requirements log

| # | Request | Delivered as | Commit |
|---|---|---|---|
| 1 | Market profile & volume flow and GEX in the Symbol tab and PDF | Sections 6.3, 4.4 | `14fd41f` |
| 2 | Options buying — which option, strike, Entry/SL/TP, reasons (+ PDF) | Section 5 | `ec566bc` |
| 3 | Paper trade robot on Options buying, capital as the only input | 8.1 | `3a56be5` |
| 4 | Common paper-trade robot for Crypto / Gold / US oil in USD | 8.2 | `83b2c8e` |
| 5 | Two buttons: INR (Nifty options + NSE stocks) and USD — the single button was confusing | 8.2 | `4f0974b` |
| 6 | Info only: entry criteria and models used; can order flow be added to the options robot? | Answered; **order flow not added** to Options buying (idea in section 12) | — |
| 7 | Volume-Price button (long unwinding / build-up / short build-up / covering by timeframe) | 6.4 | `ad8e0c1` |
| 8 | Multi Model table + 5m Multi Model (repeat every 5 min, keep history, toggle off) | 7 | `8ff3d55` |
| 9 | Paper trade 5m (INR) and (USD) driven by the 5m Multi Model | 8.3 | `4d8bebc` |
| 10 | Order flow table: LVN, LVH after VAL–VAH; order-flow pattern and exhaustion / reversal point before POC | 6.1 | `f25399a` |
| 11 | Orderflow chart marking LVN, LVH, VAL, VAH, POC, VWAP | 6.2 | `6a20298` |
| 12 | LVN not marked on the chart | LVN rule rewritten (6.1) | `304b694` |
| 13 | IVB chart and analysis | 6.5 | `bfd1aec` |
| 14 | Footprint (big chart + detailed analysis) and Gamma Blast | 6.6, 4.5 | `ded61d0` |
| 15 | This document | `symbol.md` | — |
| 16 | All analysis button (every analysis, detailed) and a Download PDF that downloads a PDF with everything | 7.1, section 9 | — |

---

## 11. Known limitations

- **Data delay (TradingView):** the app connects to the TradingView websocket anonymously by default, which gives *delayed* exchange data (NSE/BSE/MCX = 15 min, `update_mode: delayed_streaming_900`); crypto is real-time. To get the data your own plan is entitled to, an admin (browser session that opened `/admin?key=...`) pastes the `sessionid` / `sessionid_sign` cookies into the small **TradingView login** box in the Symbol tab (stored server-side in `site_settings`, never sent back to the browser; Remove button clears them). Alternatively set the server env var `TV_SESSIONID` (the `sessionid` cookie of a logged-in tradingview.com session; optionally `TV_SESSIONID_SIGN`) - the app then fetches/refreshes an auth token every 3 h. `TV_AUTH_TOKEN` can be used instead. Check with `/api/dashboard/tvstatus?tv=NSE:NIFTY` (`delayed: false` = real-time). NSE real-time also needs the NSE market-data add-on in TradingView; the plan alone does not include it.
- **No live option chain here** (NSE blocks the server, Zerodha not connected): option premiums are theoretical in the sandbox; OI walls, gamma flip, OI flow and the Option-chain model are only exercised with synthetic data. First live run should be checked by hand.
- **Delta / footprint / CVD are estimated from candles**, not from bid/ask or tick data. Index volume comes from futures; FX / commodity feeds carry tick volume.
- **Small samples:** about 300 bars per timeframe, so IB, seasonality and delta-edge statistics cover only recent sessions (24-hour markets give 2–3 IB sessions).
- **Weights and thresholds are judgement calls** (Options buying, CX scan, Multi Model, Gamma Blast score) and have not been tuned or backtested; the robots have only been tested with simulated clocks and prices.
- **Browser UI** has been checked through render harnesses and screenshots of the SVG output, not by clicking through the page.
- **Interpretations to confirm:** *LVH* = HVN; *IVB* = Initial Balance.
- **Not modelled:** crypto funding, futures margin for the index in the 5m robot, bid-ask spread on options, IV change after a move.

## 12. Ideas not yet done
- Add the Order-flow model (`_dash_orderflow`, weight about 0.8–1.0, score × 1.5, dropped when there is no volume) to Options buying — and so to the options robot — watching for double counting with the Market-profile delta proxy.
- Add Volume-Price, Multi Model, IVB, Footprint and Gamma Blast to the PDF.
- Backtest the Multi Model signal before trusting the 5m robots with more than paper money.
- Persist the 5m Multi Model history server-side instead of in the page.
