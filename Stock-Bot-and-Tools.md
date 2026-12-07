# 📈 SMA bot and helper scripts

Checked against the code on 2026-12-07.

## SMA crossover bot

[`sma_bot/sma_crossover_bot.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/sma_bot/sma_crossover_bot.py) scans the S&P 500 for stocks whose price crosses **above** its **150-day** simple moving average, and sends a Telegram alert with a 30-day chart.

- 🕒 **Schedule:** Monday–Friday at **16:35** and **18:30** `Asia/Jerusalem` (APScheduler, 5 min grace for a missed run).
- 📥 **Data:** S&P 500 symbols from Wikipedia, prices from yfinance in batches of 20 (sized for a small VM).
- ✅ **Crossover:** the current price is above the 150-day average (ending yesterday) while the previous close was strictly below it. If today's bar isn't in the data yet, the check runs on the latest two daily closes instead.
- 🛑 **Stale data:** if the latest bar is more than 3 days old (weekend, holiday), the scan is skipped.
- 1️⃣ **Once a day per ticker:** tickers alerted today are filtered out (`sma_state.json`, `SMA_ALERT_COOLDOWN_DAYS`, default 1).
- ⚠️ A ticker is recorded after the send step even if the Telegram send failed: send errors are logged only.
- 🕰️ Dates and captions use a fixed UTC+3 (`IDT`), also in winter.

| Command (from `sma_bot/`) | What it does |
| --- | --- |
| `uv run python sma_crossover_bot.py` | Runs the scheduler (what the service does) |
| `uv run python sma_crossover_bot.py --dry-run` | One scan now, logs alerts, sends nothing, saves nothing. Still fetches live data. |
| `uv run python sma_crossover_bot.py --scan-now` | One scan now, **sends real alerts**, doesn't update the state |

- 🔑 `.env`: `SMA_TELEGRAM_BOT_TOKEN`, `SMA_TELEGRAM_CHAT_ID`, separate from the soccer bot. See [`.env.example`](https://github.com/maorasis/Soccer-Monitor/blob/main/sma_bot/.env.example).
- 🚀 Service: [`sma_crossover_bot.service`](https://github.com/maorasis/Soccer-Monitor/blob/main/sma_bot/sma_crossover_bot.service), restarted by every Oracle deploy. Dependencies are shared with the soccer bot at the repository root.
- 📚 [SMA README](https://github.com/maorasis/Soccer-Monitor/blob/main/sma_bot/README.md)

## Helper scripts

| Script | What it does |
| --- | --- |
| [`sma_bot/scripts/fetch_price_at_time.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/sma_bot/scripts/fetch_price_at_time.py) | Prints a stock's last 1-minute bar at or before a given time. *`uv run python scripts/fetch_price_at_time.py ADP "2026-06-02 16:30" --tz Asia/Jerusalem`* |
| [`soccer_monitor/scripts/fetch_and_plot_trades.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/scripts/fetch_and_plot_trades.py) | Fetches a Polymarket market's price history and writes a CSV and a plot. The `1 - price` series is calculated. |
| [`reem_trading/scripts/verify_open_orders.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/reem_trading/scripts/verify_open_orders.py) | Read-only check, on Reem's real account, that the bot's open-order shortcut matches a full order lookup. Places and sends nothing. Run on a separate checkout, never the live one. |
| [`reem_trading/setup_credentials.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/reem_trading/setup_credentials.py) | Creates the source account's read credentials, or finds Reem's Telegram user ID, for `.env`. Never trades. |
| [`scripts/deploy_oracle.sh`](https://github.com/maorasis/Soccer-Monitor/blob/main/scripts/deploy_oracle.sh) | Server side of **Deploy to Oracle**: tests, pull, restart ([System overview](System-Overview#-deployment)) |
| [`scripts/setup_deploy_access.sh`](https://github.com/maorasis/Soccer-Monitor/blob/main/scripts/setup_deploy_access.sh) | One-time setup of the deploy key and the `ORACLE_SSH_KEY` / `ORACLE_KNOWN_HOSTS` secrets |
| [`scripts/notify_telegram.sh`](https://github.com/maorasis/Soccer-Monitor/blob/main/scripts/notify_telegram.sh) | Sends a host notice to the soccer bot's chat (deploys, stopped bots) |

⚠️ These scripts call external services, and some write files or change the server. Read their constants and usage before running them.

The old websocket soccer monitor (`soccer_monitor.py`, API-Football) and its team-mapping tools (`team_mapper.py`, `check_prefixes.py`) were removed on 2026-11-27 and remain only in the Git history.
