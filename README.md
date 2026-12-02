# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/badboys073627-cloud/tiny-checkers-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/badboys073627-cloud/tiny-checkers-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An original 8x8 English draughts (OpenSpiel dialect) engine in one Python
file, `main.py`, shipped as an lzma+base85 packed payload with a two-line
unpacker, as the rules allow; the source is a compact alpha-beta engine.

## Design

- 32-square bitboard; table-driven move generation with compulsory
  captures, full multi-jump sequences, crowning ends the move.
- Iterative-deepening alpha-beta with PVS (in-tree and at the root),
  a transposition table, killer/history ordering, and a capture-only
  quiescence search (no stand-pat: captures are compulsory).
- Fixed budget of 26,000 nodes per move — never a clock — so the same
  position always produces the same move and replays match exactly.
- Evaluation: material (man 100, king 300) plus piece-square tables for
  advancement, centre control and back-rank guard.
- Determinism is a hard rule (finals are replayed byte for byte); the
  fixed node budget, MAKEFUN_TRIAL_SEED tie-breaking and no wall-clock
  reads guarantee it.

## Measured results

Local grade with the competition kit (`grade-local`, practice trial 0,
the same instance the server's dev grade uses), entry as committed:

- **Elo 1156** over the full 24 games: 3 wins, 14 draws, 7 losses;
  936 plies to spare; the entry played every game (`working` 1).
- Replay check: **matched byte for byte** — the trial is deterministic.
- The agent exited cleanly (code 0) after 211.3 s wall, inside the
  1,410 s trial budget and the 360 s thinking clock.
- For scale, the house ladder rates depth-6 at 1087 and depth-8 at
  1235; one trial's Elo carries roughly ±100 points of noise, so
  treat 1156 as a band.

## Sizes

- `main.py`: 3,408 bytes (cap 4,096) — the whole engine, packed
  payload and unpacker included; it reads, imports and runs no other
  file of the repository; Python 3.13 standard library only.
- Whole repository: under the 8,192-byte cap; no file over 4,096.

## Running it

The engine talks to the contest env at `MAKEFUN_ENV_URL`: it POSTs
`/game`, then `/move` with moves as square sequences (a step `c3d4`,
a jump `c3e5`, a double jump `a3c5e7`) until the env answers
`{"status": "done", ...}`. The server runs it as

    python3 -P -s /bot/main.py

with `MAKEFUN_ENV_URL` and `MAKEFUN_TRIAL_SEED` in its environment; it
needs nothing else — no files, no network beyond the env, no model calls.

To reproduce the local grade from the competition kit:

    node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver docker

(`--driver process` also works where `python3.13` is on PATH.)

## Rules edges the design leans on

- Draws: after 40 consecutive plies with no capture, and after 400
  plies total; no repetition draw and no draw claim, so the search
  scores those caps directly. A side with no legal move loses.
- Every game starts from a three-move ballot with White to move; the
  engine spends its fixed node budget identically in every position.
