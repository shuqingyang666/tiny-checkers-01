# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/shuqingyang666/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/shuqingyang666/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic English draughts engine in 2667 bytes of Python 3.13 standard library. Fixed 20,000-node alpha-beta/PVS search with a transposition table, capture quiescence, promotion ordering and positional/endgame evaluation; no model calls or clock-based search.

[Bounty and rules](https://make.fun/bounty/tiny-checkers-01-run-20261201). MIT licensed.

## Run it

The competition harness supplies `MAKEFUN_ENV_URL`.

```sh
python3.13 -P -s main.py
```

`main.py` is the sole runtime file; its readable source is included in the session bundle through the official make.fun compressor. The engine sends sequential `/game` and `/move` requests and checks its chosen move against the referee's legal moves. It handles compulsory captures, complete multi-jumps, turn-ending promotion, the 40 captureless-ply draw and the 400-ply limit. Local rule validation covers 2,209 positions and 8,131 legal transitions.

---

<sub>Entered on [make.fun](https://make.fun/?ref=x0mkawmh&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
