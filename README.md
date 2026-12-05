> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# Moving Average Timing Backtest System · A-Share Indices / Global Indices / US Stocks / Cryptocurrency

A simple, reusable moving-average timing backtest tool. It supports **A-share indices**, **global/Hong Kong indices**, **US stocks**, and **BTC/ETH/BNB crypto spot**, and can backtest on a **daily** basis as well as on **US-stock/crypto intraday** timeframes (4h/2h/1h/30m). When the closing price crosses above the buy moving average, go fully long; when it falls below the sell moving average, close out (the buy and sell sides can use moving averages of different periods). It outputs complete performance metrics and an interactive HTML report.

## Strategy Logic

- Compute the buy moving average `MA(buy period)` and the sell moving average `MA(sell period)` on the closing price (they may be the same; when identical, the strategy reduces to a single-MA strategy).
- **Buy**: not holding and `close > buy MA` → (if the **trend filter** is enabled, the buy MA must also be > the sell MA) → open a position (fully invested).
- **Sell**: holding and `close < sell MA × (1 - sell buffer ratio)` (crossing down) → close out. The sell buffer can filter false breakouts hugging the line (e.g., with a 2% buffer, sell only after a drop exceeding 2%).
- When the price sits between the two MAs, or exactly equals an MA, keep the current position to avoid whipsaw.
- If a position is still open at the end of the backtest window, do not force-close it; the strategy equity is marked to market at the last bar's close, and the trade details show it as still holding.

## Runtime Environment

The program code is cross-platform (Python + Flask). However, the bundled `start_ui.bat` and `.venv/` are **Windows-only** —
the `.bat` cannot be executed on macOS/Linux, and `.venv/` is Windows binaries that cannot be moved across platforms.

### Windows

Just double-click **`start_ui.bat`** (or run `.venv\Scripts\python src\app.py`). The browser opens `http://127.0.0.1:5050` automatically.

To install on first run or when dependencies are missing:

```bat
.venv\Scripts\python -m pip install -r requirements.txt
```

### macOS / Linux

**Option A: One-click launch (create your own `start_ui.command`, similar to the Windows `.bat`)**

Create a file named `start_ui.command` in the project root with the following content:

```bash
#!/bin/bash
cd "$(dirname "$0")"                     # 切到脚本所在目录
if [ ! -d ".venv" ]; then                # 首次运行：自动建 venv 并装依赖
  python3 -m venv .venv
  ./.venv/bin/pip install -r requirements.txt
fi
./.venv/bin/python src/app.py            # 启动，浏览器开 http://127.0.0.1:5000
```

Then give it execute permission (only once):

```bash
chmod +x start_ui.command
```

After that, **double-click `start_ui.command`** to launch with one click (the first run automatically creates the environment and installs dependencies, so it's a bit slow; afterward it starts instantly).

> If the double-click is blocked by macOS security, right-click → "Open" → confirm once; or allow it in "System Settings → Privacy & Security".
> `start_ui.command` is created locally by each user and is already ignored by `.gitignore` (`*.command`), so it won't enter the repo.

**Option B: Manual launch**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python src/app.py            # 浏览器打开 http://127.0.0.1:5050
```

For subsequent launches: `source .venv/bin/activate && python src/app.py`.

Closing the terminal window stops the service.

> Reports are kept **in memory only and never written to disk**, so they disappear automatically once the program is closed — only the data cache (`data_cache/`) is kept locally, and you can recompute at any time. If you need to save a report, use "Save As" in the browser.

## US-Stock Intraday Needs an API Key; BTC/ETH/BNB Do Not

**Daily** backtests for A-shares / US stocks need no key; BTC/ETH/BNB use the Binance spot public K-line endpoints and also need no key. **US-stock intraday** (4h/2h/1h/30m) uses [Twelve Data](https://twelvedata.com) and requires a free key:

1. Register and get one: <https://twelvedata.com/account/api-keys> (free tier: 800 calls/day, 8 calls/min)
2. Copy `src/.env.example` to `src/.env` and fill in:
   ```
   TWELVE_DATA_API_KEY=你的key
   ```

> `src/.env` is already ignored by `.gitignore` and won't be committed. **Never upload a `.env` containing a real key to GitHub.**

## Usage: GUI

Set the parameters in the web form and click "Run Backtest" to view the interactive report right on the page:

- **Symbol**: A-share indices such as `000688`; global/HK indices such as `N225` (Nikkei 225), `HSTECH` (Hang Seng Tech), `HSI` (Hang Seng Index); US stocks such as `SOXL`, `TQQQ`; crypto such as `BTC`, `ETH`, `BNB` (`BTCUSDT`, `ETHUSDT`, `BNBUSDT` are also supported); comma-separate multiple symbols for side-by-side comparison (e.g., `000688,BTC,ETH,BNB,SOXL`). Quick buttons for common symbols are at the top.
- **Timeframe**: Daily (default; A-shares/US stocks/BTC/ETH/BNB all work) / 4h / 2h / 1h / 30m (**intraday supports US stocks and BTC/ETH/BNB**; US-stock intraday needs a Twelve Data key, BTC/ETH/BNB don't).
- **Buy MA / Sell MA / Start & End dates / Execution timing** (same-day close or next-day open) / **Commission / Slippage / Risk-free rate**.
- **Trend filter** (optional): when enabled, buy only if the buy MA is above the sell MA. Mainly used when "buy period < sell period," to avoid "one-day" trades caused by the price just crossing above the fast buy MA while still sitting below the slow sell MA.
- **Sell buffer** (optional): when the price crosses below the sell MA, sell only if the drop exceeds this ratio. For example, entering `2` means fluctuations within 2% below the line are held through, and the position is sold only once it drops more than 2%, filtering whipsaw near the line.
- **MA combination parameter optimization**: enter `START:END:STEP` (e.g., `5:120:5`) to sweep the entire "buy × sell" MA grid (K periods → K×K combinations); results show the deduplicated union of "Top 20 by Sharpe" ∪ "Top 20 by total return" (20–40 rows), with each row annotated with its inclusion reason.
- **Force refresh data cache**.

## Output Metrics

Total return, annualized return, max return during the period, max drawdown, Sharpe ratio, Sortino, Calmar, annualized volatility,
total trades, win rate, profit/loss ratio, average/max/min holding periods, all compared against a buy-and-hold benchmark;
plus a yearly return table, a monthly return heatmap, and per-trade details.

> Annualization/Sharpe are automatically converted according to the selected timeframe (stock/index daily uses 252 trading days; BTC/ETH/BNB and intraday use the actual number of bars per year derived from the data).

## Code Structure (for Easy Reuse)

| File | Responsibility |
|------|----------------|
| `src/data.py` | Data fetching: A-share indices + global/HK indices + US-stock **daily** (Sina primary, Tencent/Eastmoney fallback); US-stock **intraday** (Twelve Data); BTC/ETH/BNB **spot K-lines** (Binance Spot). Retry + CSV cache + MA warm-up; unified entry `fetch_bars(symbol, timeframe, ...)` |
| `src/strategy.py` | 策略接口 `Strategy` + `MovingAverageStrategy`（输出 0/1 持仓信号） |
| `src/engine.py` | 回测引擎：信号→权益曲线 + 交易明细，支持两种成交时点（逐 bar，与周期无关） |
| `src/metrics.py` | 由权益/交易计算全部绩效指标（年化因子 `periods_per_year` 可配） |
| `src/optimize.py` | MA 参数寻优 |
| `src/report.py` | Plotly 自包含 HTML 报告 |
| `src/core.py` | 回测编排核心 `execute(args)`，串联各模块 |
| `src/app.py` | 本地图形界面（Flask），复用 `core.execute` |
| `start_ui.bat` | Windows 一键启动（macOS/Linux 见上方「运行环境」） |

新增其它策略：继承 `strategy.Strategy` 实现 `generate_signals`，引擎与指标无需改动。

## 数据源与假设说明

- **日线**：A 股指数/美股主要使用新浪财经（`akshare` 的 `stock_zh_index_daily` / `stock_us_daily`）；全球指数使用 `index_global_hist_sina`（东方财富兜底）；港股指数使用 `stock_hk_index_daily_sina`（东方财富兜底）。免费、无需 token，缓存到 `data_cache/`。
- **BTC/ETH/BNB 现货**：Binance Spot 公开 K 线接口，免费、无需 key，仅使用现货 `BTCUSDT` / `ETHUSDT` / `BNBUSDT`，不使用合约数据。支持日线、4h、2h、1h、30m，缓存到 `data_cache/crypto_{交易对}_{周期}.csv`。
- **美股日内**：Twelve Data（需免费 key，见上）。原生 4h/2h/1h/30m，免费档约 6~7 年历史，缓存到 `data_cache/us_{代码}_{周期}.csv` 并随运行增量增长。A 股仅日线。
- 程序默认绕过系统代理（数据站点为公网）；若你的网络必须走代理，设环境变量 `BACKTEST_USE_PROXY=1`。
- 成交时点选「当日收盘」（默认）含轻微未来函数（以当日收盘价决策并成交），属常规简化；追求严谨可选「次日开盘」。
- 杠杆 ETF（如 SOXL）波动剧烈，回测结果对参数与时间框架高度敏感，**仅用于策略验证，不构成投资建议**。


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
