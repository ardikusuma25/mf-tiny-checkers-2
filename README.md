# Tiny Checkers — Bitboard Negamax Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ardikusuma25/mf-tiny-checkers-2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ardikusuma25/mf-tiny-checkers-2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in one small Python file: a 32-square bitboard searched by
negamax with PVS, LMR and futility pruning, a transposition table,
capture-only quiescence and iterative deepening under a fixed node budget —
fully deterministic, no clock. `main.py` carries the engine as a compressed
payload (the contest counts every byte, compression included); the readable
development source is kept with the author's notes.

## Engine notes

- Fixed budget of 20,000 nodes per move, iterative deepening — no wall clock anywhere, so a game replays move-for-move from the same seed.
- Move generation verified against perft counts 7 / 49 / 302 / 1,469 / 7,361 / 36,768 for depths 1–6.
- In the author's own 24-game trial rig the 20,000-node build scored Elo 1,262 against the house baseline with no time losses; larger budgets ran out of trial clock.
- The readable source is kept beside the entry as main_source.py; main.py is that source packed with the kit's own compress command.
- Every move is a pure function of the position, the move history and the trial seed — the engine never reads the clock, the network or any other file.
