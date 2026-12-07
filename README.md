# Tiny Checkers — Bitboard Negamax

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ardikusuma25/mf-tiny-checkers-2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ardikusuma25/mf-tiny-checkers-2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in one small Python file: a 32-square bitboard searched by
negamax with PVS, LMR and futility pruning, a transposition table,
capture-only quiescence and iterative deepening under a fixed node budget —
fully deterministic, no clock. `main.py` carries the engine as a compressed
payload (the contest counts every byte, compression included); the readable
development source is kept with the author's notes.
