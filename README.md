# US Market Health Monitor

A **monitor of the US stock market** in Python. It tracks the main US indexes (S&P 500, Dow Jones, Nasdaq, Russell 2000), the VIX and two macro series, turns them into a daily **state**, labels every day as **calm or turbulent**, draws an interactive **dashboard** and **refreshes itself every weekday**.

Academic project for *Programming Fundamentals* by Cesar Cabañas. Nothing here is investment advice.

## What it does

| Stage | What happens | Main function |
|---|---|---|
| 1. Ingestion | Downloads index closes (Yahoo Finance) and the 10-year yield and unemployment rate (FRED) into one daily table | `fetch_data()` |
| 2. State computation | Log returns, 21-day volatility, drawdowns, VIX z-score, yield change, 63-day correlations | `compute_state()` |
| 3. Storage | Saves prices and one JSON snapshot per day in SQLite | `save_prices()`, `save_snapshot()` |
| 4. Regime detection | Gaussian mixture model labels each day calm or turbulent and gives the probability | `detect_regimes()` |
| 5. Dashboard | Three-panel Plotly figure with turbulent periods shaded | `build_dashboard()` |
| 6. Auto-update | Repeats the whole cycle on a schedule | `refresh_monitor()`, `run_forever()` |

```
Yahoo Finance + FRED -> fetch_data -> compute_state -> detect_regimes -> build_dashboard
                            |                               |
                            +-------> SQLite (market_monitor.db) <-------+
                                        ^
                       refresh_monitor() <- run_forever()  (every weekday, 17:30)
```

## Quick start

Requires Python 3.10 or newer and an internet connection (Yahoo Finance and FRED).

```bash
git clone https://github.com/cesxr-cs-droid/market-monitor.git
cd market-monitor

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook notebooks/market_monitor_demo.ipynb
```

## How to use it

1. **Run the cells from top to bottom** (Kernel > Restart & Run All). The first cell installs the libraries if you skipped `pip install`.
2. **Ingestion** prints the number of rows and the date range. The last date should be the latest trading day. The raw table is also saved to `data.xlsx`.
3. **State and storage**: the last rows of the state table appear, and `Database ready at market_monitor.db` confirms the database.
4. **Regimes** prints how many days fall in each regime and the average features of each. The turbulent group should show the higher VIX and volatility.
5. **Dashboard** opens the interactive figure: S&P 500 with turbulent periods shaded, VIX against the 10-year yield, and rolling correlations. Hover, zoom and toggle series in the legend.
6. **Auto-update**: the last cell runs `refresh_monitor(backfill=True)` once, which fills the database with one snapshot per day of history. Then:

```python
run_forever()                    # every weekday at 17:30 (your computer's clock)
run_forever(every_minutes=1)     # demo mode: refresh every minute
```

`run_forever()` blocks the notebook while it runs; stop it with the interrupt button. Use it on your own computer or a server, not in Colab. Refreshing twice never duplicates data, because both writes are upserts.

## The three main libraries and how they are used

### 1. `yfinance`: getting the market data
Downloads the closing level of all five tickers in a single call. The result has two-level columns, and `["Close"]` keeps only the closing prices.

```python
market = yf.download(list(INDEXES.values()), start=start, end=end,
                     auto_adjust=True, progress=False)["Close"]
```

`end` is exclusive in yfinance, so the code adds one day to include today's close. It is an unofficial scraper of Yahoo Finance, which is fine for a class project but can change without notice. The FRED series come from `pandas-datareader`, and the unemployment rate is shifted 35 days so the monitor never uses a number before it was published.

### 2. `pandas` (with `NumPy`): computing the state
Every feature is a rolling window that looks backward only, so the row for day t never uses data after day t.

```python
log_rets = np.log(out[PRICE_INDEXES]).diff()
out[f"{col}_Volatility_21d"] = log_rets[col].rolling(VOL_WINDOW).std() * np.sqrt(YEAR)
out[f"{col}_Drawdown"] = out[col] / out[col].cummax() - 1
```

`np.log(...).diff()` gives daily log returns. `rolling(21).std() * sqrt(252)` is the volatility over the last month, expressed per year. `cummax()` is the running all-time high, so the drawdown is 0 at a peak and negative below it. pandas also does the date alignment: `unrate.reindex(df.index, method="ffill")` picks, for each trading day, the latest unemployment figure that was already public.

### 3. `scikit-learn`: detecting market regimes
A Gaussian mixture model groups days into two clusters using the VIX, the 21-day volatility of the S&P 500 and the 21-day change of the 10-year yield.

```python
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
gmm = GaussianMixture(n_components=n_components, n_init=10, random_state=seed)
labels = gmm.fit_predict(X_scaled)
turbulent = int(X["VIX"].groupby(labels).mean().idxmax())
```

`StandardScaler` puts the three features on the same scale. `n_init=10` fits the model from ten starting points and keeps the best. The cluster with the higher average VIX is named "turbulent", so labels cannot flip between runs. `gmm.predict_proba(...)` also gives `P_Turbulent`, the probability that each day is turbulent.

## Also used

| Library | Role |
|---|---|
| `pandas-datareader` | Macro series from FRED (10-year yield, unemployment) |
| `sqlite3` + `json` | Local database with prices and daily state snapshots |
| `plotly` | Interactive three-panel dashboard |
| `schedule` | Weekday refresh in `run_forever()` |
| `openpyxl` | Excel export of the raw table (`data.xlsx`) |

## Repository structure

```
market-monitor/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── market_monitor_demo.ipynb        # presentation edition: ingestion -> dashboard + auto-update
│   └── market_monitor_extended.ipynb    # adds Monte Carlo simulation and validation (not part of the presentation)
└── docs/
    └── timeline.pdf                  # final 10-week timeline
```

Created when the notebook runs: `market_monitor.db` (the monitor's memory) and `data.xlsx` (the raw table).

## Limitations

- `yfinance` is unofficial, so downloads can break when Yahoo changes something. Rerun if a ticker fails.
- FRED serves the already revised unemployment value, not the one known on the day.
- The regimes are statistical clusters, not official economic states, and the dashboard labels are fitted on the whole history.
- Only two regimes are modeled. Testing three (`n_components=3`) is a natural next step.
