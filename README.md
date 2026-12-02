# Tiny Checkers — 4 KB checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ghroeslan/tiny-checkers/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ghroeslan/tiny-checkers/reward.svg)

Entry for the [make.fun Tiny Checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

A deterministic English draughts (8x8, OpenSpiel dialect) engine in a single
`main.py` (3,598 bytes, Python 3.13 stdlib only), built for the make.fun
"Tiny Checkers" bounty.

## How it plays

- 32-square bitboards with precomputed step/jump tables
- Alpha-beta search with iterative deepening to a fixed **12,000-node**
  budget per move (deterministic: no clock, no unseeded randomness)
- Transposition table (packed-int keys), 2 killer moves per ply, history
  heuristic, quiescence through forced captures
- Evaluation: material (man 100 / king 130) + piece-square tables
  (advance, centre, back-rank) + a trade term favouring exchanges when ahead
- Talks to the house environment over HTTP (`MAKEFUN_ENV_URL`):
  `POST /game`, `POST /move`; move strings use algebraic notation

## Results (local, kit's own env server + scorer)

- Practice trials 0–2 (NODES=12000): **Elo 1242** (trial-0), mean ≈1242
- Head-to-head vs the house baseline port (checkers-lite, fixed depth 7,
  no TT / no ordering / no quiescence): **7 wins, 1 draw, 0 losses**
  (score 0.938, ≈ +470 Elo)
- Clock use per 24-game trial: ~198 s of the 360 s limit; slowest move
  531 ms (limit 10 s/move)

## Files

- `main.py` — the engine (packed: LZMA + base85 of the golfed source)
- `LICENSE` — MIT
- `README.md` — this file
