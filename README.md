# Tiny checkers engine

An original 8x8 English draughts (OpenSpiel dialect) engine in one Python
file, `main.py`, shipped as an lzma+base85 packed payload with a two-line
unpacker, as the rules allow; the unpacked source is a compact alpha-beta
engine written for this competition.

## Design

- 32-square bitboard; table-driven move generation with compulsory
  captures, full multi-jump sequences, and crowning ending the move.
- Iterative-deepening alpha-beta with PVS (in-tree and at the root), a
  transposition table, killer/history move ordering, and a capture-only
  quiescence search (no stand-pat: captures are compulsory, so a leaf is
  never a position with a capture to make).
- The search runs under a fixed budget of 26,000 nodes per move — never a
  clock — so the same position always produces the same move and a replay
  reproduces the live game exactly.
- Evaluation: material (man 100, king 300) plus piece-square tables for
  advancement, centre control and back-rank guard.
- Determinism is a hard rule here (every final trial is replayed and
  must match byte for byte); the fixed node budget, tie-breaking seeded
  from MAKEFUN_TRIAL_SEED and no wall-clock reads guarantee it.

## Measured results

Local grade with the competition kit (`grade-local`, practice trial 0,
the same instance the server's dev grade uses), entry as committed:

- **Elo 1156** over the full 24 games: 3 wins, 14 draws, 7 losses;
  936 plies to spare; the entry played every game (`working` 1).
- Replay check: **matched byte for byte** — the trial is deterministic.
- The agent exited cleanly (code 0) after 211.3 s wall, well inside the
  1,410 s trial wall budget; per-move answers stay far under the 10 s
  move limit and the 360 s trial thinking clock.
- For scale, the calibrated house ladder rates depth-6 at 1087 and
  depth-8 at 1235, so this grade sits between them. One practice
  trial's Elo carries roughly ±100 points of noise, and each trial
  draws a fresh house variation, so treat 1156 as a band.

## Sizes

- `main.py`: 3,408 bytes (cap 4,096), the whole engine including the
  packed payload and its unpacker.
- Whole repository at the submitted commit: under the 8,192-byte cap
  (5,158 bytes before this README revision), no file over 4,096 bytes.
- `main.py` reads, imports and runs no other file of the repository;
  Python 3.13 standard library only.

## Running it

The engine talks to the contest env at `MAKEFUN_ENV_URL`: it POSTs
`/game` to start or fetch the game in play, then `/move` with moves as
square sequences (a step `c3d4`, a jump `c3e5`, a double jump `a3c5e7`)
until the env answers `{"status": "done", ...}`. The server runs it as

    python3 -P -s /bot/main.py

with `MAKEFUN_ENV_URL` and `MAKEFUN_TRIAL_SEED` in its environment; it
needs nothing else — no files, no network beyond the env, no model calls.

To reproduce the local grade from the competition kit:

    node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver docker

(`--driver process` also works where `python3.13` is on PATH.)

## Rules edges the design leans on

- A game is drawn after 40 consecutive plies with no capture, and after
  400 plies in total; there is no draw by repetition and no draw claim,
  so the search scores those caps directly instead of repetition tables.
- A side with no legal move loses; mate and draw handling in the search
  follows the 40-ply/400-ply rules exactly.
- Every game starts from a three-move ballot with White to move, and
  the trial's level schedule adapts to results, so the engine spends
  its fixed node budget the same way in every position rather than
  saving time for stronger opponents.
