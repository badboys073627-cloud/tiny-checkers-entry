# Tiny checkers engine

An original 8x8 English draughts engine in one Python file (shipped as an
lzma-packed payload, as the rules allow; the unpacked source is a compact
alpha-beta engine). Bitboard board, table-driven move generation with
compulsory captures and full multi-jump sequences, iterative-deepening
alpha-beta with PVS, a transposition table, killer/history move ordering and
a capture-only quiescence search, all under a fixed node budget (never a
clock, so replays match). Evaluation: material (man 100, king 300) plus
piece-square tables for advancement, centre control and back-rank guard.
It plays the env at MAKEFUN_ENV_URL: /game, then /move until done.
