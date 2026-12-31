# Test cases: automated futures trading bot

**Tested:** a Python bot that trades Nasdaq futures through the TopstepX API, with a local dashboard and an AI chat.
**Date:** December 30, 2026
**Method:** the bot's real code, run offline on a separate copy. The exchange, the AI service and the clock were replaced with fakes, and connections outside the PC were blocked. No real orders were placed. Saved data was tested on copies.

First run, before any fix:

| Run | Passed | Failed | Not run |
|---|---|---|---|
| 15 | 7 | 8 | 0 |

Failed cases are explained in [BUG_REPORTS.md](BUG_REPORTS.md).

**Retest after the fixes, same day: 15 run, 15 passed.** The fixes are in a separate copy of the bot. [Retest results](#retest-after-the-fixes) are below.

| ID | Feature | Steps | Expected | Actual | Pass/Fail | How it was run |
|---|---|---|---|---|---|---|
| TC-01 | Trade entry and exit | Send a buy signal for 10 contracts. Let the price fall to the stop. | One buy, one stop and one target order. After the stop: flat, target cancelled, loss of $400 recorded. | After entry: position +10, stops [(10, 19980.0)], targets [(10, 20040.0)]. After the stop: position +0, stops [], targets [], day P&L -400. Alerts: ['🟢 IN LONG 10 MNQ @ 20,000.00', '❌ OUT -$400 (stop)'] | **Pass** | Trader, broker and API client against the fake exchange |
| TC-02 | Signals | Run the strategy on real past prices. Recalculate each signal from recent days using only the bars known at that minute. | The same signals both ways, so the bot never uses future prices. | 8 of 8 signals on the last [redacted] signal days were identical when recalculated using only the bars known at that minute | **Pass** | Real strategy code on a copy of the price file |
| TC-03 | Dashboard chat | Ask "Why did we go long?" with an API key set. | The question and live state go to Claude, and the answer shows in the chat. | Chat shows [('you', 'Why did we go long?'), ('claude', '[redacted]')]. The question and live state were sent: True | **Pass** | Chat code called directly, Claude faked |
| TC-04 | Chat, bad input | Send a blank message, text that is not JSON, a number, a list, and a 12,000-character question. | Every request gets a reply. The long question is kept or the user is told. | Replies: {'blank': 200, 'not JSON': 200, 'number': 'RemoteDisconnected', 'list': 'RemoteDisconnected'}. A 12,000-character question got status 200 and was silently dropped | **Fail** | HTTP requests to a private test copy of the dashboard |
| TC-05 | Chat, API failure | Ask a question while the Claude API returns an error. | A clear message in the chat, no crash. | Chat replied: "Couldn't get an answer (RuntimeError: 503 overloaded)." | **Pass** | Chat code called directly, Claude faked to fail |
| TC-06 | Saved data after a restart | Load copies of the saved messages and trades, then send a new alert. | The latest messages (up to 300) and all trades reload, and message numbering continues. | 300 of 419 saved messages reloaded (limit 300), next id 420 follows 419, 4 of 4 trades reloaded | **Pass** | Real loading code on copies of the data files |
| TC-07 | Daily loss stop | Lose $2,000, which is over the daily limit, then send another signal. | The bot stops for the day and sends no new entry. | Day P&L -2000, bot state: 'daily loss stop hit (-$2,000)', entries sent: 1 | **Pass** | Trader and broker against the fake exchange |
| TC-08 | Daily loss stop after a restart | Lose $2,000, restart the bot the same day, then send another signal. | The bot remembers the loss and stays stopped. | Before restart: day P&L -2000, 'daily loss stop hit (-$2,000)'. After restart: day P&L +0, state None, new entries sent: 1 | **Fail** | Full main loop, run twice on a fake clock |
| TC-09 | Restart with a trade open | Restart while a trade is open. Send a signal on the first bar, and in a second run one bar later. | No new trade until the old one is closed. | New entries while the old trade was open: 1 when the signal came on the first bar after the restart, 0 when it came one bar later. Position in the first case: +0 (was +10) | **Fail** | Full main loop on a fake clock |
| TC-10 | Emergency stop | Create STOP.txt during a trade, then send a new signal. | Trade closed, orders cancelled, no new entry. | Exchange: position +0, stops [], targets []. Entries after the stop file: 0. Alerts: ['🟢 IN LONG 10 MNQ @ 20,000.00', '🛑 KILL SWITCH', '❌ OUT +$0 (kill switch)'] | **Pass** | Trader and broker against the fake exchange |
| TC-11 | Emergency stop, connection drops | Create STOP.txt during a trade while the connection is down, then restore it and wait a minute. | The bot tries again and closes the trade. | First close attempt failed (1 error). One minute after the connection came back: position +10, stops [(10, 19980.0)], targets [(10, 20040.0)]. Alerts: ['🟢 IN LONG 10 MNQ @ 20,000.00'] | **Fail** | Trader and broker, API timeouts faked |
| TC-12 | Order reply lost | The exchange accepts a buy for 10 but its reply never arrives. | The position is 10. The order is not sent again blindly. | Buy orders sent for one signal: 2. Exchange: position +20, stops [(10, 19980.0)], targets [(10, 20040.0)] (signal size was 10) | **Fail** | Broker and API client, lost reply faked |
| TC-13 | Connection drops during entry | The buy goes through, then the connection drops while the bot waits for the fill. | The position gets a stop, or is closed. | Error: ApiError. Five minutes later: position +10, stops [], targets []. Bot thinks it is in a trade: False | **Fail** | Trader and broker, API timeouts faked |
| TC-14 | Late trade history | A trade hits its stop, but the exchange lists the closing trade a few seconds late. | The bot waits and records the $400 loss. | Real result -400. Bot recorded P&L 0, exit price nan, day P&L +0. Alert: '❌ OUT +$0 (closed)' | **Fail** | Trader and broker, late reply faked |
| TC-15 | Login refused | The exchange refuses the login for 5 minutes. | The bot keeps running and sends no more than 5 alerts. | 60 identical error alerts in 5 minutes. Bot was still running at the end: True | **Fail** | Full main loop on a fake clock |

"stops [(10, 19980.0)]" means one stop order for 10 contracts at 19,980.

## Unit tests, first run

34 tests run, 26 passed, 8 failed. Each failure is a logged bug, and no test was changed to hide one.

| Group | Test | Result |
|---|---|---|
| Chat | blank question ignored | Pass |
| Chat | chat history survives restart | Pass |
| Chat | refusal gets a plain reply | Pass |
| Chat | without a key it explains how to add one | Pass |
| Dashboard | page still readable when exit price is unknown | **Fail** |
| Dashboard | state is served | Pass |
| Dashboard | unknown page is 404 | Pass |
| LiveBroker | one empty position reply does not remove the stop | **Fail** |
| LiveBroker | position closed if fill is past the stop | Pass |
| LiveBroker | position closed if stop order is refused | Pass |
| LiveBroker | set stop moves the real order to a valid tick | Pass |
| LiveBroker | short entry places buy stop and buy target | Pass |
| LiveBroker | target hit cancels the stop | Pass |
| MainLoop | feed only adds closed bars | Pass |
| MainLoop | switches to the new contract after a rollover | **Fail** |
| SimBroker | stop counts first when one bar hits both | Pass |
| Sizing | combine accounts do not auto size | Pass |
| Sizing | size tiers | Pass |
| Sizing | unknown account is refused | Pass |
| TopstepXClient | find contract picks active front month | Pass |
| TopstepXClient | gives up after five tries | Pass |
| TopstepXClient | login refused raises clear error | Pass |
| TopstepXClient | order not sent twice when reply is lost | **Fail** |
| TopstepXClient | read request is retried after server error | Pass |
| Trader | closed trade is saved to file | Pass |
| Trader | daily profit cap stops new trades | Pass |
| Trader | kill switch closes a position left from before a restart | **Fail** |
| Trader | kill switch tries again after a failed close | **Fail** |
| Trader | late trade history still counts the loss | **Fail** |
| Trader | no entry after [redacted] | Pass |
| Trader | restart halt survives the first bar | **Fail** |
| Trader | second signal ignored while in a trade | Pass |
| Trader | signal skipped if price already past target | Pass |
| Trader | time exit closes the trade | Pass |

## Retest after the fixes

| ID | First run | Retest | What happened in the retest |
|---|---|---|---|
| TC-01 | Pass | **Pass** | After entry: position +10, stops [(10, 19980.0)], targets [(10, 20040.0)]. After the stop: position +0, stops [], targets [], day P&L -400. Alerts: ['🟢 IN LONG 10 MNQ @ 20,000.00', '❌ OUT -$400 (stop)'] |
| TC-02 | Pass | **Pass** | 8 of 8 signals on the last [redacted] signal days were identical when recalculated using only the bars known at that minute |
| TC-03 | Pass | **Pass** | Chat shows [('you', 'Why did we go long?'), ('claude', '[redacted]')]. The question and live state were sent: True |
| TC-04 | Fail | **Pass** | Replies: {'blank': 200, 'not JSON': 400, 'number': 400, 'list': 400}. A 12,000-character question got status 200 and was kept |
| TC-05 | Pass | **Pass** | Chat replied: "Couldn't get an answer (RuntimeError: 503 overloaded)." |
| TC-06 | Pass | **Pass** | 300 of 419 saved messages reloaded (limit 300), next id 420 follows 419, 4 of 4 trades reloaded |
| TC-07 | Pass | **Pass** | Day P&L -2000, bot state: 'daily loss stop hit (-$2,000)', entries sent: 1 |
| TC-08 | Fail | **Pass** | Before restart: day P&L -2000, 'daily loss stop hit (-$2,000)'. After restart: day P&L -2000, state 'daily loss stop hit (-$2,000)', new entries sent: 0 |
| TC-09 | Fail | **Pass** | New entries while the old trade was open: 0 when the signal came on the first bar after the restart, 0 when it came one bar later. Position in the first case: +10 (was +10) |
| TC-10 | Pass | **Pass** | Exchange: position +0, stops [], targets []. Entries after the stop file: 0. Alerts: ['🟢 IN LONG 10 MNQ @ 20,000.00', '🛑 KILL SWITCH', '❌ OUT +$0 (kill switch)'] |
| TC-11 | Fail | **Pass** | First close attempt failed (1 error). One minute after the connection came back: position +0, stops [], targets []. Alerts: ['🟢 IN LONG 10 MNQ @ 20,000.00', '🛑 KILL SWITCH', '❌ OUT +$0 (kill switch)'] |
| TC-12 | Fail | **Pass** | Buy orders sent for one signal: 1. Exchange: position +10, stops [(10, 19980.0)], targets [(10, 20040.0)] (signal size was 10) |
| TC-13 | Fail | **Pass** | Error: none. Five minutes later: position +0, stops [], targets []. Bot thinks it is in a trade: False |
| TC-14 | Fail | **Pass** | Real result -400. Bot recorded P&L -400.0, exit price 19980.0, day P&L -400. Alert: '❌ OUT -$400 (stop)' |
| TC-15 | Fail | **Pass** | 1 identical error alerts in 5 minutes. Bot was still running at the end: True |

- **Unit tests:** the same 34 tests, unchanged, now all pass. Another 7 were added for harder versions of the same failures, and they pass too (41 in total).
- **Test setup changes:** TC-08's test setup was missing the `logs` folder that the bot creates at startup. After adding it, all 15 cases were run on the original code again, with the same result as the first run (7 passed, 8 failed).
- **Side effects:** a replay of one year of real prices gave exactly the same trades before and after the fixes.
- **Not tested:** the fixes have not been run against the real exchange.

| Added test | Result |
|---|---|
| daily loss from today only is restored | Pass |
| emergency stop closes leftover trade after failures | Pass |
| emergency stop retries when the close itself is refused | Pass |
| long outage during entry is closed when the connection returns | Pass |
| lost order that never arrived opens nothing | Pass |
| result that never arrives is reported not guessed | Pass |
| trading resumes after the leftover trade closes | Pass |

Parts marked [redacted] were removed to keep the trading strategy private. No result was changed.

## Run them again

From the bot folder. They are offline and use fake data unless you give the first one a folder of copied data files.

```
python tests/run_test_cases.py path/to/copied_data
python -m unittest tests.test_bot tests.test_fixes -v
```
