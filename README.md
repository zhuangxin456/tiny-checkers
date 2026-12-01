[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/zhuangxin456/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/zhuangxin456/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers — a 4 KB checkers engine

An English-draughts engine in a single `main.py` of **3,575 bytes**, written for
the make.fun bounty [Tiny Checkers](https://make.fun/bounty/tiny-checkers-01-run-20261201)
("the strongest checkers engine in 4 KB of Python"). Python 3 standard library
only; it talks to the contest env over HTTP (`MAKEFUN_ENV_URL`) and plays the
whole gauntlet by itself.

## How it plays

- Full rules move generation (compulsory captures, multi-jumps, crowning ends
  the move), verified move-for-move against the official env.
- Negamax search with alpha-beta pruning, a transposition table, iterative
  deepening and capture quiescence — sized by a **fixed node budget**, never by
  a clock, so replays reproduce the same moves.
- A per-game node allowance keeps the whole trial far inside the 360 s clock
  even if every game runs to the ply cap.
- Evaluation: material (man 100, king 195) plus piece-square tables for
  advancement, centre control and king centralisation, tuned by self-play A/B
  tests and measured on the official practice ladder (Elo ≈ 1,190, level 5–6).

The committed `main.py` packs the engine as a zlib-compressed payload that it
unpacks and execs (compression is allowed by the rules; payload and unpacker
together are the 3,575 bytes).

## Layout

- `main.py` — the whole engine, the only file the contest runs.
- `LICENSE` — MIT.
