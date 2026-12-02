# Tiny Draughts

A deterministic English draughts entry for tiny-checkers-01-run-20261201.
Python 3.13 standard library only. Run `python3.13 -P -s main.py` with
`MAKEFUN_ENV_URL` supplied by the competition harness.

The entire engine is in main.py, including its official makefun-compress/v1
LZMA source payload and unpacker. It reads no other repository file, uses no random numbers, calls no
model, and never reads a clock or changes search according to timing.

Rules: compulsory forward captures by men; short kings; complete multi-jumps;
crowning ends the move; no-capture draw at 40 ply; total-ply draw at 400 with
the official adjudication precedence. No repetition draw.

Search: deterministic iterative deepening negamax, alpha-beta/PVS, transposition
table keyed by board/turn/draw counters, capture quiescence, verified late quiet
reductions, killer/history ordering and promotion/capture bonuses. Each move
has a fixed 32,000-node budget; only complete iterations are played. A sole
legal move is returned immediately. Evaluation combines men=100, kings=130,
advancement, center, edge/back-rank terms and endgame conversion terms.

Use the official unmodified kit to grade:
`node cli/makefun.mjs grade-local --kit . --bot <this-directory> --driver process --worktree`

MIT license. The accompanying external report contains the actual local
scores, test evidence and transcript/bundle validation results.
