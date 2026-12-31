# Bug reports: automated futures trading bot

Found on December 30, 2026 with the tests in [TEST_CASES.md](TEST_CASES.md). Results come from offline tests with a fake exchange unless a live log is mentioned.

**13 bugs found, 12 fixed and retested, 1 open.** The fixes are in a separate copy of the bot and are not in the live one yet.

| ID | Severity | Bug | Status |
|---|---|---|---|
| BUG-01 | Critical | A lost reply makes the bot send the same order twice | Fixed, retest passed |
| BUG-02 | Critical | A dropped connection during entry leaves a trade with no stop | Fixed, retest passed |
| BUG-03 | Critical | The emergency stop gives up after one failed try | Fixed, retest passed |
| BUG-04 | High | A loss is recorded as $0 when trade history arrives late | Fixed, retest passed |
| BUG-05 | High | A restart forgets the daily loss stop | Fixed, retest passed |
| BUG-06 | High | One empty reply about positions cancels the stop on an open trade | Fixed, retest passed |
| BUG-07 | High | A signal on the first bar after a restart is traded over an open position | Fixed, retest passed |
| BUG-08 | High | The emergency stop ignores a trade left from before a restart | Fixed, retest passed |
| BUG-09 | High | The bot keeps using the old contract after a rollover | Fixed, retest passed |
| BUG-10 | Medium | The dashboard stops updating when an exit price is unknown | Fixed, retest passed |
| BUG-11 | Medium | A refused login sends the same alert every 5 seconds | Fixed, retest passed |
| BUG-12 | Low | The chat drops very long questions and fails on odd input | Fixed, retest passed |
| BUG-13 | Medium | A trade closed right at entry is left out of the day total | Open |

## BUG-01: A lost reply makes the bot send the same order twice

**Severity:** Critical  
**Status:** Fixed, retest passed  
**Found by:** TC-12, unit test "order not sent twice when reply is lost"

**Steps to reproduce**
1. Send a buy signal for 10 contracts.
2. Let the exchange fill it, but drop the reply.

**Expected:** The bot checks what happened before sending again. Position: 10.

**Actual:** It sends the buy again. Position: 20, with a stop for only 10.

**Cause:** `strat3/topstepx.py`, `_post`: retries every request up to 5 times, including new orders.

**Fix:** New orders are never sent twice. If a reply is lost, the bot looks for the position instead.

**Retest:** Passed on December 30, 2026. TC-12.

## BUG-02: A dropped connection during entry leaves a trade with no stop

**Severity:** Critical  
**Status:** Fixed, retest passed  
**Found by:** TC-13

**Steps to reproduce**
1. Send a buy signal.
2. Drop the connection while the bot waits for the fill.

**Expected:** The trade gets a stop, or is closed once the connection returns.

**Actual:** The trade stays open with no stop or target, and the bot does not know it is in a trade.

**Cause:** `strat3/broker.py`, `enter`: an error while checking the fill ends the function before the stop is placed.

**Fix:** The bot keeps checking through the outage. If it cannot confirm the trade, it closes it, and keeps trying until that works.

**Retest:** Passed on December 30, 2026. TC-13 and the added long-outage test.

## BUG-03: The emergency stop gives up after one failed try

**Severity:** Critical  
**Status:** Fixed, retest passed  
**Found by:** TC-11, unit test "kill switch tries again after a failed close"

**Steps to reproduce**
1. Open a trade.
2. Create STOP.txt while the connection is down.
3. Restore the connection.

**Expected:** The bot keeps trying until the trade is closed.

**Actual:** It never tries again, so the trade stays open.

**Cause:** `strat3/trader.py`, `_kill`: marks the job as done before closing the trade.

**Fix:** The bot keeps trying until the trade is confirmed closed.

**Retest:** Passed on December 30, 2026. TC-11 and the added refused-close test.

## BUG-04: A loss is recorded as $0 when trade history arrives late

**Severity:** High  
**Status:** Fixed, retest passed  
**Found by:** TC-14, unit test "late trade history still counts the loss". Also seen in the live log on December 30, 2026: exit price `nan`, P&L 0.

**Steps to reproduce**
1. Open a trade and let it hit its stop.
2. Return an empty trade history on the first request.

**Expected:** The bot asks again and records the $400 loss.

**Actual:** It records $0, so the loss does not count toward the daily loss stop.

**Cause:** `strat3/broker.py`, `_realized`: treats an empty history as a result of 0.

**Fix:** The bot waits up to 60 seconds for the result. If it never comes, it says so instead of recording $0.

**Retest:** Passed on December 30, 2026. TC-14 and the added missing-result test.

## BUG-05: A restart forgets the daily loss stop

**Severity:** High  
**Status:** Fixed, retest passed  
**Found by:** TC-08

**Steps to reproduce**
1. Lose more than the daily limit.
2. Restart the bot the same day.
3. Send another signal.

**Expected:** The bot stays stopped for the day.

**Actual:** Day P&L goes back to $0 and it opens a new trade.

**Cause:** `strat3/trader.py`: the day total is only kept in memory.

**Fix:** After a restart, the bot reads today's saved trades and applies the daily limits again.

**Retest:** Passed on December 30, 2026. TC-08.

## BUG-06: One empty reply about positions cancels the stop on an open trade

**Severity:** High  
**Status:** Fixed, retest passed  
**Found by:** Unit test "one empty position reply does not remove the stop"

**Steps to reproduce**
1. Open a trade.
2. Return an empty position list once.

**Expected:** The bot checks again before acting.

**Actual:** It decides the trade is closed and cancels the stop. The trade is still open.

**Cause:** `strat3/broker.py`, `poll`: trusts a single reply.

**Fix:** The bot needs two empty replies in a row, one second apart, before it treats a trade as closed.

**Retest:** Passed on December 30, 2026. Unit test.

## BUG-07: A signal on the first bar after a restart is traded over an open position

**Severity:** High  
**Status:** Fixed, retest passed  
**Found by:** TC-09, unit test "restart halt survives the first bar"

**Steps to reproduce**
1. Restart the bot with a trade open.
2. Send a signal on the first bar that closes.

**Expected:** No new trade until the old one is closed.

**Actual:** It sends a new entry.

**Cause:** `strat3/trader.py`, `on_bar_close`: the new-day reset also clears the "position from before a restart" block.

**Fix:** The block now starts at launch and stays until the old trade is closed.

**Retest:** Passed on December 30, 2026. TC-09.

## BUG-08: The emergency stop ignores a trade left from before a restart

**Severity:** High  
**Status:** Fixed, retest passed  
**Found by:** Unit test "kill switch closes a position left from before a restart"

**Steps to reproduce**
1. Restart the bot with a trade open.
2. Create STOP.txt.

**Expected:** The trade is closed, as the README says.

**Actual:** The trade stays open.

**Cause:** `strat3/trader.py`, `_kill`: only closes trades opened since the last start.

**Fix:** The emergency stop now closes every position on the traded contract, including ones from before a restart.

**Retest:** Passed on December 30, 2026. Unit test and the added leftover-trade test.

## BUG-09: The bot keeps using the old contract after a rollover

**Severity:** High  
**Status:** Fixed, retest passed  
**Found by:** Unit test "switches to the new contract after a rollover"

**Steps to reproduce**
1. Leave the bot running overnight while the active futures contract changes.
2. Send a signal the next morning.

**Expected:** The order uses the new contract.

**Actual:** The order uses the old contract.

**Cause:** `run_bot.py`, `main`: looks up the contract only at startup.

**Fix:** The bot looks up the active contract every morning.

**Retest:** Passed on December 30, 2026. Unit test.

## BUG-10: The dashboard stops updating when an exit price is unknown

**Severity:** Medium  
**Status:** Fixed, retest passed  
**Found by:** Unit test "page still readable when exit price is unknown". The running bot's status reply also contained `NaN` on December 30, 2026.

**Steps to reproduce**
1. Record a trade whose exit price is unknown (see BUG-04).
2. Load the dashboard status.

**Expected:** Valid JSON, with the price left empty.

**Actual:** The reply contains `NaN`, which browsers reject. From the page code, it would then show "bot not running".

**Cause:** `strat3/dashboard.py`, `_json`.

**Fix:** Unknown values are sent as empty, and the page shows "unknown".

**Retest:** Passed on December 30, 2026. Unit test (status data only; the page text was not checked in a browser).

## BUG-11: A refused login sends the same alert every 5 seconds

**Severity:** Medium  
**Status:** Fixed, retest passed  
**Found by:** TC-15. The live log has 393 of these errors in 33 minutes on December 18, 2026.

**Steps to reproduce**
1. Refuse the login for 5 minutes.

**Expected:** At most 5 alerts (limit chosen for this test).

**Actual:** 60 identical alerts, which push older messages off the dashboard.

**Cause:** `run_bot.py`, error handling in the main loop.

**Fix:** The same error is sent at most once every 10 minutes.

**Retest:** Passed on December 30, 2026. TC-15.

## BUG-12: The chat drops very long questions and fails on odd input

**Severity:** Low  
**Status:** Fixed, retest passed  
**Found by:** TC-04

**Steps to reproduce**
1. Send a 12,000-character question.
2. Send a number, then a list, in place of the question.

**Expected:** The question is shortened or the user is told. Odd input gets an error reply.

**Actual:** The long question disappears although the reply says OK. Odd input closes the connection with no reply.

**Cause:** `strat3/dashboard.py`, `do_POST`.

**Fix:** Long questions are shortened to 2,000 characters. Odd input gets an error reply.

**Retest:** Passed on December 30, 2026. TC-04.

## BUG-13: A trade closed right at entry is left out of the day total

**Severity:** Medium  
**Status:** Open  
**Found by:** Reading the code while fixing BUG-02, then confirmed with an offline check on both versions

**Steps to reproduce**
1. Send a buy signal.
2. Let the price jump past the stop before the order fills.

**Expected:** The bot closes the trade and counts its result toward the daily loss stop.

**Actual:** The bot closes the trade, but does not save it or add it to the day total.

**Cause:** `strat3/broker.py`, `enter`: these early closes only send a problem alert.
