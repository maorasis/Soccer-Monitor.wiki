# 🛠️ Soccer Monitor internals

Verified against the code on 2026-11-27. The user guide is on the [Home](Home) page.

## Overview

One daemon, [`live_under_monitor.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/live_under_monitor.py), polls live full-game Under markets, compares asks with per-league limits, and sends alerts and a daily report. It talks to the **Polymarket Gamma and CLOB HTTP APIs** and **Telegram**.

| Module | Responsibility |
|---|---|
| [`live_under_monitor.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/live_under_monitor.py) | Market discovery, order-book polling, alert claims and rearms, `main` |
| [`daily_report.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/daily_report.py) | Alert log, outcome lookups, the once-a-day report |
| [`bot_ui.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/bot_ui.py) | Telegram control panel |
| [`config_manager.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/config_manager.py) | Supported leagues and persisted settings |
| [`common.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/common.py) | Telegram delivery, API health, error alerts, market-title parsing |

The earlier websocket monitor (`soccer_monitor.py`, with API-Football) and its team-mapping tools (`team_mapper.py`, `check_prefixes.py`, `team_mapping.json`) were removed on 2026-11-27. They remain in the Git history.

## Configuration and state

| Item | Details |
|---|---|
| `config_state.json` | Loaded by `RuntimeConfig`: active leagues, per-league Under limits, alert cooldown, schedule, daily-report switch. Held in memory and saved atomically (temp file + replace). A failed save restores the previous in-memory value. Not watched for external edits. Legacy fields `global_threshold` and `league_thresholds` are ignored and dropped on the next save. |
| `live_under_alerts.sqlite3` | Sits beside the config. Holds claimed token IDs, scheduled rearms, `alert_log`, and the days whose report was sent (`daily_reports`). |
| `soccer_monitor/.env` | Loaded with `python-dotenv` by `common.py`. Variables already set take precedence. Requires `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`. Never commit it. |

⚠️ There is no inter-process locking or automatic reload. Never run two daemons with the same config path or bot token.

## Live Under polling

- **Startup:** `main` wires `RuntimeConfig`, a shared HTTP session, the SQLite history, `ApiHealth`, error delivery and the Telegram panel, and runs the daily-report task beside the poll loop.
- **Schedule:** `run_polls` checks the saved schedule at 15-second boundaries. Start and end use the configured IANA timezone. An end earlier than the start means an overnight window.
- **Discovery:** `fetch_live_markets` follows Gamma keyset pages. It returns tokens for enabled leagues, live events within 4 hours of kickoff, open full-game totals, and supported Under lines.
- **Prices:** `poll_once` fetches CLOB books in batches of 100 tokens. `lowest_ask` ignores invalid or non-positive-size asks.
- **Limit:** comes from `RuntimeConfig.get_under_threshold`, either the default or the league override. The first observed ask at or below the limit qualifies.
- **Claims and rearms:** before sending, the alert is claimed by token in SQLite, and the message's rearm button is saved. A rearm schedules one follow-up after the delay printed on the button. That follow-up is sent if the market is still eligible and the ask meets the current limit.
- **Delivery outcome:**
  - An explicit failure releases the claim, or restores the pending rearm, so it can be retried.
  - An uncertain result keeps the claim, to avoid duplicates.
  - Delivered and uncertain alerts, follow-ups included, are written to `alert_log`.
- **Live Markets screen:** fetches markets and books on every open or page change, and reads limits from the current config. It shows only enabled leagues with active games and a valid ask at or below the league-and-line limit. A failed fetch shows an error.

## Daily report

[`daily_report.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/daily_report.py) checks once a minute.

1. **When:** from 09:00 (monitoring timezone) it looks at the **previous** local day only. It sends if the report is on, that day has at least one logged alert, and its report wasn't sent yet. A day skipped while the report was off is never sent later.
2. **Outcomes:** each unresolved alert is looked up at the CLOB market endpoint by condition ID (Gamma's `conditionId`). This alert's token marked `winner` = win. Another token marked `winner` = loss. No winner yet = pending.
3. **Retries:** failed lookups retry every minute until 10:00. After that, the report is sent with those alerts pending.
4. **Math:** one share at the alerted ask. A win earns `1 - ask`, a loss costs the ask. Pending alerts are excluded from the total.
   **Peak bid:** every poll, `record_peak_bids` raises `alert_log.peak_bid` to the current best bid for unresolved alerts on that token from the last 6 hours. The report shows `min(peak_bid, 95¢)` when it is at least 92¢ (`SELL_TARGET_MIN` / `SELL_TARGET_MAX`), otherwise the top bid.
5. **Delivery:** an explicit Telegram failure retries on the next check. A sent or uncertain report is recorded in `daily_reports` and not repeated.

The menu's **Daily Report** button toggles `RuntimeConfig.daily_report_enabled`. Alerts are logged either way.

## Control panel and health

- **Auth:** [`bot_ui.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/bot_ui.py) checks the configured chat ID on messages and callbacks. `start_bot_polling` refuses to start if the ID is missing or invalid.
- **Inputs:** Aiogram states hold pending threshold, schedule and cooldown inputs, and `/cancel` clears them. Prices are entered in cents, stored as dollar fractions, and saved by `RuntimeConfig`. Bulk edits write the line for all supported leagues, disabled ones included.
- **Health:** `ApiHealth` records the results of calls the daemon already makes. Status never probes services.
- **Error alerts:** `ErrorAlertHandler` queues eligible ERROR logs with a call-site cooldown. Telegram send errors are marked so a Telegram failure isn't reported through Telegram.
- **Source:** [`common.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/common.py): `ApiHealth`, `ErrorAlertHandler`, `error_alert_loop`, `TelegramSender`.

## Deployment and tests

- **Dependencies and Python compatibility:** [pyproject.toml](https://github.com/maorasis/Soccer-Monitor/blob/main/pyproject.toml), with versions locked in [uv.lock](https://github.com/maorasis/Soccer-Monitor/blob/main/uv.lock).
- **Service:** [`soccer_monitor.service`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/soccer_monitor.service) starts the daemon. Operations are covered in the [deployment guide](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/oracle_daemon_guide.md).
- **Tests:** `unittest` classes in [`tests/`](https://github.com/maorasis/Soccer-Monitor/tree/main/soccer_monitor/tests/). They run offline, with HTTP and Telegram simulated. From `soccer_monitor/` run `uv run python -m unittest`. [GitHub Actions](https://github.com/maorasis/Soccer-Monitor/blob/main/.github/workflows/tests.yml) runs the same command, plus the Reem suite, on every push and pull request.

## Helper script

[`fetch_and_plot_trades.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/scripts/fetch_and_plot_trades.py) finds the configured Gamma market, fetches its first token's price history, and writes a CSV and a plot to the working directory. The second series (`1 - price`) is calculated, not a fetched order book. It calls external services and writes files, so check its constants and working directory before running it.

## More information

- [Soccer README](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/README.md)
- [Oracle deployment guide](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/oracle_daemon_guide.md)
