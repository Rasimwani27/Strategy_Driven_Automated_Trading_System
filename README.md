# Strategy_Driven_Automated_Trading_System
A deterministic, rule-based trading system for BTC/USDT perpetual futures on 3-minute
candles, with a historical backtester, a Binance testnet execution layer, and a Streamlit
dashboard.

There is no machine learning anywhere in this. Every decision is a fixed boolean chain:
given the same candles and the same configuration, the agent emits the same decisions
every time.

---

## Quick start

```bash
git clone git@github.com:hus7ayn/RASIM_FIN_2.git
cd RASIM_FIN_2

python3 -m venv .venv
.venv/bin/pip install -r requirements.txt

.venv/bin/python -m pytest tests/          # 35 tests
.venv/bin/streamlit run dashboard/app.py   # dashboard on localhost:8501
```

Nothing above needs API keys. Credentials are only required to place orders on the
Binance testnet (see [Live testnet](#live-testnet)).

---

## The strategy

**Instrument** BTC/USDT perpetual futures · **Timeframe** 3-minute candles · **Times** IST

### Candle classification

Candles are classified by *geometry*, not direction. A candle qualifies only if its open
sits within 2% of the candle's range from one extreme and its close within 10% of the
range from the opposite extreme:

- **GREEN** — open ≈ low, close ≈ high (bullish shape)
- **RED** — open ≈ high, close ≈ low (bearish shape)

Anything else is unclassified and can never produce a signal, which is most candles.

### Session range and key levels

Each trading day begins at **05:30 IST**. Between 05:30 and 18:30 the agent tracks the
session high and low. An extreme is only accepted once a RED↔GREEN reversal occurs near
it (pivot confirmation), which is meant to reject isolated wick spikes. If nothing
confirms by 18:30, it falls back to the raw high/low so a day is never left with no
levels, and records which source it used in `usedUnconfirmedFallback`.

At 18:30 the range freezes and produces:

```
fib0  = session high      step = range / 6
fib1  = session low       6 levels projected above and below the 05:30 anchor
fib0.5 = midpoint
```

An operator can override the swing high/low for any given day via `set_manual_swings`.

### Entry

On each candle close, **all five** must hold:

1. Inside the **18:30–21:30 IST** trade window
2. No position currently open
3. A valid two-candle reversal — `RED→GREEN` → BUY, `GREEN→RED` → SELL
4. An EMA-7 break in the same direction
5. A key-level break in the same direction, on the same candle

Any failure produces a HOLD carrying the reason, which is what makes the decision log
auditable.

### Risk

| Parameter | Value |
|---|---|
| Risk per trade | `min($100, 3% of capital)` |
| Stop distance | 0.25% of entry price |
| Position size | `risk ÷ stop_distance`, clamped to `13 × capital` notional |
| Reward:risk | 1 : 4.5 |
| Fees modelled | 0.05% per side (taker) |

Position size is derived *from* the stop distance, not the other way round. The 0.25%
figure comes from the data: in the trade window a 3-minute candle's range is 0.148% of
price at the median and 0.241% at the 75th percentile, so a stop at 0.25% sits just
outside normal noise.

Exits are evaluated against each candle's intrabar high/low, using stop and target
**prices** fixed at entry.

---

## Layout

```
trading_agent.py          strategy engine + backtest engine
strategies/               name → strategy registry (registry.py, admin_levels_reversal.py)
data_pipeline/            historical fetch, EMA, backtest driver
binance_testnet.py        ccxt client, order placement
live_testnet_runner.py    live polling loop
dashboard/                Streamlit app
  app.py                    Backtest Analytics (home)
  pages/1_Live_Monitor.py   live session state, position controls, exchange connection
  pages/2_Trade_History.py  searchable trade log
  pages/3_Analysis.py       performance metrics and charts
  analytics.py              all statistics
  position_manager.py       amend TP/SL, partial booking
  trade_log.py              persistent trade records
tests/                    35 pytest tests
```

---

## Running a backtest

```bash
.venv/bin/python -m data_pipeline.main \
    --symbol "BTC/USDT:USDT" \
    --start-date 2025-07-27 \
    --end-date 2026-07-27
```

Fetches candles, computes EMA-7, replays them through the strategy, and writes a CSV plus
a `*_backtest.json` summary into `data_pipeline/data/`. Any file matching
`*_backtest.json` there appears automatically in the dashboard's file picker.

Useful flags: `--key-levels` to supply levels manually, `--manual-swings` to override a
specific day's swing high/low, `--capital`, `--strategy`.

---

## Dashboard

```bash
.venv/bin/streamlit run dashboard/app.py
```

| Page | Shows |
|---|---|
| **Backtest Analytics** | performance stats, equity and drawdown curves, monthly/weekday breakdowns, charts, CSV/JSON/PDF export |
| **Live Monitor** | live session state, projected level ladder, market status, open position with editable TP/SL and partial booking, exchange connection |
| **Trade History** | every active and completed trade, with search, filters, sorting, and a detail view showing partial exits and TP/SL changes |
| **Analysis** | net profit, achieved risk:reward, win rate, average duration, biggest win/loss, and supporting charts |

---

## Live testnet

Requires Binance **testnet** credentials. Every endpoint points at
`demo-fapi.binance.com`, so a mainnet key cannot trade through this code.

```bash
export BINANCE_TESTNET_API_KEY=...
export BINANCE_TESTNET_API_SECRET=...

.venv/bin/python live_testnet_runner.py --key-levels 60200,60350,59800
```

Keys can also be entered in the dashboard's Exchange connection panel, where they are
held in session memory only — never written to disk, never logged. For a hosted
deployment, use `st.secrets` instead.

Order placement defaults to validate-only everywhere. `live_testnet_runner.py` is
hard-coded to validate-only; the dashboard requires an explicit toggle.

---

## Testing

```bash
.venv/bin/python -m pytest tests/ -v
```

Must be invoked as a module so the repository root lands on the path. Coverage: session
range and level projection, no-repaint-after-finalize, manual swing override, the
raw-extreme fallback, candle classification, the trade window, intrabar exit behaviour,
and the position sizing / P&L / fee model.

---

## Deployment

Deploys to Streamlit Community Cloud from GitHub:

1. [share.streamlit.io](https://share.streamlit.io) → sign in with GitHub
2. **Create app** → repository `Strategy_Driven_Automated_trading_System`, branch `main`, main file
   `dashboard/app.py`

Pushes to `main` redeploy automatically. Note that the Live Monitor calls Binance's
public API, which may be unreachable from Streamlit's servers depending on region.

---

## Status and known limitations

The engineering is sound — deterministic, separated, tested at its core. The **strategy
result is not**. Measured over 2025-07-27 → 2026-07-27 on real data:

| | |
|---|---|
| Trades | 27 |
| Win rate | 18.5% |
| Gross P&L | +$50 (+0.5%), profit factor 1.02 |
| **Net of fees** | **−$1,030 (−10.3%)**, profit factor 0.67 |

Effectively breakeven before costs, and clearly unprofitable after them — $1,080 of fees
against $50 of gross edge.

Open issues:

- **Level selection takes the first match in list order, not the nearest to price.** With
  a dense ladder, which level triggers is close to arbitrary.
- **The ladder compresses on quiet sessions** (`step = range / 6`), so the strategy
  preferentially trades the thinnest liquidity of the week — 86% of trades landed on
  Saturday or Sunday.
- **No time-based exit.** Average hold is ~8 hours against a 3-hour trade window, so
  positions carry overnight. Funding costs and gap risk are not modelled.
- **Pivot confirmation rarely fires**, so most days finalize on the raw-extreme fallback
  and the wick-rejection rule is largely not in effect.
- **Only one strategy is registered**, so the registry abstraction is unproven beyond a
  single implementation.
- **No dashboard test coverage** — the 35 tests cover the engine, not the UI layer.
- **`IMPLEMENTATION.md` is out of date** in places (session window, sizing formula, and
  the claim that there is no UI). `README.md` and `REPORT.html` reflect the current code.

`dashboard/make_demo_data.py` generates a synthetic dataset for populating the dashboard
during UI work. It is invented, not a backtest — anything derived from it should not be
presented as strategy performance.
