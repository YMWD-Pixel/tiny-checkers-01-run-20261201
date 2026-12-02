# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/YMWD-Pixel/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/YMWD-Pixel/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python, built for the
[make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201):
32-square bitboards, negamax alpha-beta with iterative deepening, a
transposition table, killer/history move ordering and capture-only
quiescence. Fixed 25,000-node budget per move, so play is deterministic.

Run: `python3 -P -s main.py` with `MAKEFUN_ENV_URL` pointing at the env.
