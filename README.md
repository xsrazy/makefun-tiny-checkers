# makefun-tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/xsrazy/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/xsrazy/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4,096 bytes of Python: bitboard negamax with alpha-beta pruning, a transposition table, killer and history move ordering, capture quiescence, late-move reductions, and iterative deepening to a fixed node budget per move. It plays 8x8 English draughts against the house ladder, from a random mover up to a 125,000-node search giving two men's odds. Deterministic: fixed node budget, no clock, no randomness.

## Run it

```sh
MAKEFUN_ENV_URL=<trial env url> python3 main.py
```

`main.py` is a packed payload (lzma) of the readable `source.py` in this repository; the unpacker and the payload together stay under the 4,096-byte cap.

---

<sub>Entered on [make.fun](https://make.fun/?ref=vt8phga2&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
