# 🧭 System overview

Checked against the code on 2026-12-07. The user guides are on [⚽ Home](Home) and [🤖 Reem Trading Bot](Reem-Trading-Bot).

The repository holds **three separate bots**. Each one has its own folder, `.env`, state, systemd service and Telegram bot.

| Folder | Bot | Talks to | Service |
| --- | --- | --- | --- |
| [`soccer_monitor/`](https://github.com/maorasis/Soccer-Monitor/tree/main/soccer_monitor) | Live soccer **Under** alerts and a daily report. Never trades. | Polymarket Gamma + CLOB HTTP APIs, Telegram | [`soccer_monitor.service`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/soccer_monitor.service) |
| [`reem_trading/`](https://github.com/maorasis/Soccer-Monitor/tree/main/reem_trading) | Copies one Polymarket account into Reem's account | Polymarket APIs (`polymarket-client` SDK), Polygon RPC (cash balance), Telegram | [`reem_trading.service`](https://github.com/maorasis/Soccer-Monitor/blob/main/reem_trading/reem_trading.service) |
| [`sma_bot/`](https://github.com/maorasis/Soccer-Monitor/tree/main/sma_bot) | S&P 500 150-day SMA crossover alerts with charts | Wikipedia, Yahoo Finance (yfinance), Telegram | [`sma_crossover_bot.service`](https://github.com/maorasis/Soccer-Monitor/blob/main/sma_bot/sma_crossover_bot.service) |

## 📦 Dependencies

- **Soccer + SMA** share the root [`pyproject.toml`](https://github.com/maorasis/Soccer-Monitor/blob/main/pyproject.toml) and [`uv.lock`](https://github.com/maorasis/Soccer-Monitor/blob/main/uv.lock). Run `uv sync` once at the root. On the server they use the root `venv/`.
- **Reem** has its own [`pyproject.toml`](https://github.com/maorasis/Soccer-Monitor/blob/main/reem_trading/pyproject.toml) and `uv.lock`. Run `uv sync --frozen` inside `reem_trading/`. On the server it uses `reem_trading/.venv/`.

## 🔐 Configuration and state

| Bot | `.env` | State (keep it when moving servers) |
| --- | --- | --- |
| Soccer | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | `config_state.json` (settings), `live_under_alerts.sqlite3` (alerts, rearms, alert log, reports, league tags) |
| Reem | Source read credentials, Reem's signing credentials, `REEM_TELEGRAM_BOT_TOKEN`, `REEM_TELEGRAM_USER_ID` | `copy_state.sqlite3` **with its sidecar files** (trades, orders, Pause, queued notices) |
| SMA | `SMA_TELEGRAM_BOT_TOKEN`, `SMA_TELEGRAM_CHAT_ID` | `sma_state.json` (tickers already alerted) |

- 🔐 Never commit a `.env`. Each folder has a `.env.example`.
- ⚠️ Never run two copies of the same bot. Soccer has no locking; Reem refuses a second instance.

## 🚀 Deployment

- The live bots run on an Oracle Ubuntu server, all from one checkout at `/home/ubuntu/soccer_monitor`.
- **Actions → Deploy to Oracle** ([workflow](https://github.com/maorasis/Soccer-Monitor/blob/main/.github/workflows/deploy-oracle.yml)) runs [`scripts/deploy_oracle.sh`](https://github.com/maorasis/Soccer-Monitor/blob/main/scripts/deploy_oracle.sh) on the server:
  1. Preflight checks, then the tests on the new code.
  2. Pull, dependencies, restart of **soccer** and **SMA**.
  3. **Reem** restarts only if its own code changed: `SIGUSR1` → it exits keeping its open orders and starts on the new code. No `/pause` needed.
- Exit codes: `0` deployed or up to date · `2` stopped before any change · `3` tests failed · `4` update failed · `5` a service did not start.
- 📣 The soccer bot's chat gets `✅ Deployed …` after a deploy, and `🛑 <bot> stopped …` when a bot crashed 5 times in 15 min and systemd stopped restarting it ([`bot-failure-notify@.service`](https://github.com/maorasis/Soccer-Monitor/blob/main/scripts/systemd/bot-failure-notify@.service), [`notify_telegram.sh`](https://github.com/maorasis/Soccer-Monitor/blob/main/scripts/notify_telegram.sh)).
- Manual steps: [Oracle reload guide](https://github.com/maorasis/Soccer-Monitor/blob/main/ORACLE_RELOAD.md) · [Soccer deployment guide](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/oracle_daemon_guide.md).

## 🧪 Tests

| Bot | Command | Notes |
| --- | --- | --- |
| Soccer | `cd soccer_monitor && uv run python -m unittest` | Offline: HTTP and Telegram are simulated |
| Reem | `cd reem_trading && uv run python -m unittest discover -s tests` | Offline |
| SMA | none | Use `--dry-run` (fetches live data, sends nothing) |

[GitHub Actions](https://github.com/maorasis/Soccer-Monitor/blob/main/.github/workflows/tests.yml) runs the Soccer and Reem suites on every push and pull request.

More: [Soccer internals](Soccer-Monitors) · [SMA bot and tools](Stock-Bot-and-Tools)
