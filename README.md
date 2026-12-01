[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Greamer215/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Greamer215/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine

Entry for make.fun's [The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201): the strongest checkers
engine that fits in 4,096 bytes of Python.

`main.py` is the whole engine as committed: an lzma-packed payload produced by
the make.fun kit's `compress` command from the readable source
(`checkers_engine.py`, kept beside the entry for the transcript bundle, not
committed). It plays English draughts exactly as the contest's env serves it:
compulsory captures with forced continuation, forward-only captures for men,
crowning ends the move, and the 40-ply no-capture draw.

The engine is a negamax alpha-beta search with a transposition table,
iterative deepening under a fixed node budget (never a clock, so replays play
the same moves), killer-move ordering, capture quiescence, and a material +
piece-square evaluation (man 100, king 290). It talks to the env at
`MAKEFUN_ENV_URL` over HTTP: `POST /game` for the game in play, `POST /move`
for each move it picks.
