# 🛠️ Soccer Monitor internals

Checked against the code on 2026-12-07. The user guide is on the [Home](Home) page.

## Overview

One daemon, [`live_under_monitor.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/live_under_monitor.py), polls live full-game Under markets, compares asks with per-league limits, and sends alerts and a daily report. It talks to the **Polymarket Gamma and CLOB HTTP APIs** and **Telegram**. It never places orders.

| Module | Responsibility |
|---|---|
| [`live_under_monitor.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/live_under_monitor.py) | Poll loop, alert claims and rearms, fair value, `main` |
| [`market_discovery.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/market_discovery.py) | Gamma events, league matching, Under markets, CLOB order books, best ask and bid |
| [`market_diagnostics.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/market_diagnostics.py) | **Report Missing Alert**: parses a Polymarket link and explains why a match didn't alert |
| [`daily_report.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/daily_report.py) | Alert log, outcome lookups, peak bids, the daily report and 7-day stats |
| [`bot_ui.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/bot_ui.py) | Telegram control panel (aiogram) |
| [`config_manager.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/config_manager.py) | Supported leagues, default limits, saved settings, league tags |
| [`common.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/common.py) | Telegram delivery, API health, error alerts, market-title parsing |

## Configuration and state

| Item | Details |
|---|---|
| `config_state.json` | Loaded by `RuntimeConfig`: active leagues, per-league Under limits, alert cooldown, schedule, daily-report and fair-value switches. Held in memory and saved atomically (temp file + replace). A failed save restores the previous in-memory value. Not watched for external edits. |
| `live_under_alerts.sqlite3` | Beside the config. Claimed token IDs, scheduled rearms, `alert_log`, sent reports (`daily_reports`) and league tag aliases (`league_tags`). |
| `soccer_monitor/.env` | Loaded with `python-dotenv` by `common.py`. Variables already set take precedence. Requires `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`. Never commit it. |

**Defaults** (`config_manager.py`):

| Setting | Default |
|---|---|
| Under limits | U5.5 80¢ · U6.5 85¢ · U7.5 85¢ · U8.5 92¢ |
| Rearm delay (cooldown) | 15 min (allowed 2–1,440) |
| Schedule | 14:00–23:00 Asia/Jerusalem |
| Leagues on | Premier League, La Liga, Serie A, Bundesliga, Ligue 1, Primeira Liga, Eredivisie, Israeli Premier League, Belgian Pro League, Swiss Super League, World Cup, UEFA Nations League |

⚠️ There is no inter-process locking or automatic reload. Never run two daemons with the same config path or bot token.

## League matching

- Each supported league has a list of Gamma tag labels (`SUPPORTED_LEAGUES[...]["polymarket_tags"]`). An event belongs to the first league whose label matches one of its tags **exactly**, case-insensitively.
- On first start the labels are seeded into the `league_tags` table. Lookups read that table, so aliases approved with **Add tag** apply from the next scan without a restart.
- A label can belong to one league only.
- Gamma's own labels are used, not the URL slugs: e.g. "Israel Premier League", "Belgium Pro League", "Switzerland Super League".

## Live Under polling

- **Startup:** `main` wires `RuntimeConfig`, a shared HTTP session, the SQLite history, `ApiHealth`, error delivery and the Telegram panel, and runs the daily-report task beside the poll loop.
- **Schedule:** `run_polls` checks the saved schedule at 15-second boundaries. Start and end use the configured IANA timezone. An end earlier than the start means an overnight window.
- **Discovery:** `fetch_live_markets` follows Gamma pages. It keeps live events in enabled leagues within 4 hours of kickoff, open full-game totals, and the supported Under lines (5.5–8.5).
- **Prices:** `fetch_order_books` fetches CLOB books in batches of 100 tokens. `lowest_ask` ignores invalid prices and non-positive sizes.
- **Limit:** `RuntimeConfig.get_under_threshold` gives the league override or the default. The first observed ask at or below the limit qualifies.
- **Claims and rearms:** before sending, the alert is claimed by token in SQLite and the message's rearm button is saved. A tap schedules one follow-up after the delay on the button. It is sent if the market is still live and the ask meets the current limit.
- **Delivery outcome:**
  - An explicit failure releases the claim, or restores the pending rearm, so it can be retried.
  - An uncertain result keeps the claim, to avoid duplicates.
  - Delivered and uncertain alerts, follow-ups included, are written to `alert_log`.
- **Live Markets screen:** fetches markets and books on every open or page change. It shows enabled leagues only, with a valid ask at or below the current limit. It never sends alerts.

## Fair value

`estimate_fair_value` (on by default, Settings → 📈 Fair Value):

1. Reads the current score from the market and takes the **other** Under lines of the same match.
2. Uses only books with both a bid and an ask and a spread of at most 10¢ (`MAX_FAIR_VALUE_SPREAD`). At least two such lines are needed.
3. Each line implies an expected number of remaining goals under a Poisson model. The estimate is a spread-weighted average, kept inside the range every line's bid/ask allows.
4. Returns the Poisson probability that the target line stays Under. If the lines disagree, or data is missing, the alert shows "unavailable".

## Daily report

[`daily_report.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/daily_report.py) checks once a minute.

1. **When:** from 09:00 (monitoring timezone) it looks at the **previous** local day only. It sends if the report is on, the day has at least one logged alert, and its report wasn't sent yet. A day skipped while the report was off is never sent later.
2. **Outcomes:** each unresolved alert is looked up at the CLOB market endpoint by `conditionId`. This alert's token marked `winner` = Under won. Another token marked `winner` = lost. No winner yet = pending.
3. **Retries:** failed lookups retry every minute until 10:00. After that the report is sent with those alerts pending.
4. **Peak bid:** every poll, `record_peak_bids` raises `alert_log.peak_bid` for unresolved alerts from the last 6 hours, and sets `target_at` the first time the bid is ≥ 92¢.
5. **Win rule:** ✅ if the Under won **or** the bid reached the 92–95¢ window (`SELL_TARGET_MIN` / `SELL_TARGET_MAX`). The 🎯 price is `min(peak_bid, 95¢)`, with the minutes until `target_at`.
6. **Result ¢ per line:** Under won = 100¢ − ask, sold at 🎯 = 🎯 − ask, loss = −ask. There is no daily total.
7. **Rearms:** each follow-up is its own `alert_log` row. `alerts_for_day` merges rows per token (first time and ask, best peak bid, earliest `target_at`), so a market is one line and counts once.
8. **7-day stats** (`STATS_DAYS`): win rate overall, then per line and per alerted price range (<84¢ / 84–87¢ / 88¢+), each on its own row.
9. **Delivery:** an explicit Telegram failure retries on the next check. A sent or uncertain report is recorded in `daily_reports` and not repeated. Long reports are cut at 4,000 characters with an "…and N more" line.

## Control panel and health

- **Auth:** `bot_ui.py` checks the configured chat ID on messages and callbacks. `start_bot_polling` refuses to start if the ID is missing or invalid.
- **Inputs:** aiogram states hold pending limit, schedule and cooldown inputs; `/cancel` clears them. Prices are entered in cents and stored as dollar fractions. **All leagues** writes the line for every supported league, disabled ones included.
- **Health:** `ApiHealth` records the calls the daemon already makes (Gamma, order books, Telegram). **Status** never probes a service.
- **Error alerts:** `ErrorAlertHandler` sends ERROR logs to Telegram at most once per hour per code location (`ERROR_ALERT_COOLDOWN`). An API failing for 30 min sends one alert (`SUSTAINED_OUTAGE_ALERT`). A Telegram failure is never reported through Telegram.

## Deployment and tests

- **Dependencies:** root [pyproject.toml](https://github.com/maorasis/Soccer-Monitor/blob/main/pyproject.toml), locked in [uv.lock](https://github.com/maorasis/Soccer-Monitor/blob/main/uv.lock).
- **Service:** [`soccer_monitor.service`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/soccer_monitor.service). Deploys go through **Actions → Deploy to Oracle** ([System overview](System-Overview#-deployment)).
- **Tests:** `unittest` classes in [`tests/`](https://github.com/maorasis/Soccer-Monitor/tree/main/soccer_monitor/tests/), offline with HTTP and Telegram simulated. From `soccer_monitor/` run `uv run python -m unittest`. CI runs them on every push and pull request.

## Helper script

[`fetch_and_plot_trades.py`](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/scripts/fetch_and_plot_trades.py) finds the configured Gamma market, fetches its first token's price history, and writes a CSV and a plot to the working directory. The `1 - price` series is calculated, not fetched. It calls external services and writes files, so check its constants first.

## More information

- [Soccer README](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/README.md)
- [Oracle deployment guide](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/oracle_daemon_guide.md)
