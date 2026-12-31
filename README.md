# Bug cases: trading bot 1

QA test cases and bug reports for a Python bot that trades Nasdaq futures through the TopstepX API.

| | First run | Retest after fixes |
|---|---|---|
| Test cases passed | 7 of 15 | 15 of 15 |
| Unit tests passed | 26 of 34 | 41 of 41 (7 added) |

13 bugs were found. 12 are fixed and retested in a separate copy of the bot, and 1 is open.

- [Test cases](TEST_CASES.md): steps, expected and actual results, and the retest.
- [Bug reports](BUG_REPORTS.md): severity, steps to reproduce, cause and fix.

All tests ran offline against a fake exchange, so no real orders were placed. The bot's code is not included here, so the test commands and code paths in these files refer to the private project.
