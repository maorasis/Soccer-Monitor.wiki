# ⚽ Football Under Monitor

A Telegram bot that alerts you when live soccer **Under** markets on Polymarket get cheap. It only sends information. It never places orders.

**Before you start:** the bot must be running and your chat configured by the host. Installation: [Oracle deployment guide](https://github.com/maorasis/Soccer-Monitor/blob/main/soccer_monitor/oracle_daemon_guide.md). Technical details: [Soccer Monitors](Soccer-Monitors).

## 👀 How it works

About every **15 seconds** during your monitoring hours, the bot checks the **lowest ask** (cheapest sell offer) of live, full-game Under markets in your enabled leagues:

| Market | Wins if total goals are | Default limit |
| --- | --- | ---: |
| Under 5.5 | 5 or fewer | 80¢ |
| Under 6.5 | 6 or fewer | 85¢ |
| Under 7.5 | 7 or fewer | 85¢ |

- **Alert rule:** ask **at or below** the limit → alert with match, league, line, ask, limit and a Polymarket link.
  *Example:* Under 5.5 at 79¢, limit 80¢ → alert.
- **First look counts:** the price doesn't need to drop while the bot watches. Already low on the first check is enough.
- **Once per market:** each market alerts once, even across restarts, unless you [rearm](#-rearm-an-alert) it.
- **Prices move:** prices and order books can change between checks and before you open the link.

## 🚀 Control panel

1. Open the bot's chat in Telegram and send `/start` or `/menu`.
2. Tap buttons. **Main menu** / **Back** return.
3. Send `/cancel` to abort a threshold or schedule edit.

Only the configured chat can control the bot. No response? Ask the host to check the chat ID.

## 🏆 Leagues

**Manage Leagues** → tap a league to toggle it (✅ on / ❌ off).

- Only enabled leagues are checked. Disabling keeps the league's saved limits.
- Supported leagues include **Primeira Liga** 🇵🇹 and **Eredivisie** 🇳🇱. On bots set up before they were added, they start disabled.

## 🎯 Alert limits

The limit is the highest ask that triggers an alert. Enter it in **cents**: `80` = 80¢, `85.5` = 85.5¢. Allowed range: above 0, up to 100.

| Goal | Steps |
| --- | --- |
| One league | **Edit Thresholds** → league → line → send value → wait for confirmation |
| One line, all leagues | **Edit Thresholds → All leagues** → line → send value → wait for confirmation |
| View limits | **View Thresholds** (✏️ = custom, unmarked = default; also shows enabled state; **Next** / **Previous** to browse) |

"All leagues" overwrites that line in **every** league, disabled ones included. Other lines stay as they are.
*Example:* Under 6.5 → `88` sets 88¢ for Under 6.5 everywhere. Under 5.5 and 7.5 don't change.

## ⚽ Live Markets

**Live Markets** shows active games in enabled leagues, listing only Under markets whose ask is **at or below** that league-and-line limit. Markets above the limit or with no ask are hidden.
*Example:* with an 80¢ limit, 79¢ and 80¢ appear; 82¢ doesn't.

- Shows the current limit and the fetch time.
- Every open or page change fetches again, even outside monitoring hours. Prices can change after the fetch.
- Viewing never sends alerts. A listed market may already have alerted.
- A failed fetch shows an error.

## 🔁 Rearm an alert

Tap **Rearm in 15 min** on an alert to get **one** follow-up for that market line:

- The countdown starts when you tap. Tapping again doesn't restart it.
- After it ends, the first poll that finds the market live and the ask at or below the current limit sends the follow-up. Until then, it stays pending while the market is live.
- The follow-up has its own rearm button.

**Change the delay:** **Alert Cooldown** in `/menu` → whole number from **2 to 1,440** minutes. This applies to future alerts only. Existing buttons and scheduled rearms keep their timing.

Rearms survive restarts (stored in `live_under_alerts.sqlite3`). Keep that file when moving the server.

## 🕒 Monitoring hours

**Monitoring Schedule** shows the hours, whether monitoring is active now, and the next start if not. Default: **14:00–23:00 Asia/Jerusalem**.

To change: **Change schedule** → send `start end timezone`, e.g. `14:00 23:00 Asia/Jerusalem` → wait for confirmation. The change applies from the next poll.

- 24-hour times. IANA timezone name, e.g. `Europe/London`.
- Start and end must differ. Overnight works: `22:00 02:00 Asia/Jerusalem`.

## 🗓 Daily report

After a day with at least one alert, you get a summary at **09:00** (monitoring timezone). No alerts, no report.

- **Per alert:** time, match, line, alerted ask and result: **won ✅ / lost ❌ / pending ⏳**.
- **Total:** as if you'd bought one share at each alerted ask. A win earns 100¢ − ask. A loss costs the ask.
  *Example:* 80¢ win + 85¢ loss → +20¢ and −85¢ = **−65¢ on 165¢**.
- **Sell window (92–95¢):** after each alert the monitor records the highest bid seen while the match was live. If it reached 92¢, the alert shows **🎯 sell N¢**, the best price you could have sold at inside 92–95¢ (a bid above 95¢ shows as 95¢). Otherwise it shows the **top bid**. The summary counts how many alerts reached the window. Bids are checked every poll (15 s), so a short spike between polls can be missed.
- **On/off:** **Daily Report** in `/menu` (the button shows the current state). Alerts are still recorded while it's off. Reports missed while it's off aren't sent later. Exception: turning it back on the same day still sends the previous day's report.

## 🔔 Status, testing and troubleshooting

- **Status:** active leagues, schedule, default limits, number of custom limits, daily report on/off, and recorded API health.
- **Send Test Notification:** a labeled test through the alert channel. It doesn't count as an alert. It reports success, failure or uncertain.

**No alerts?** Check that:
1. The server is running.
2. The league is enabled.
3. You're within monitoring hours.
4. A market's ask is at or below its limit. Use **Live Markets** and its timestamp.
5. The market hasn't already alerted (see **Status**).
6. Delivery works. Use the test notification.
