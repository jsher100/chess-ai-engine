# Chess AI Engine

A Python chess engine that picks a move by searching a fixed number of plies: minimax with alpha-beta pruning, captures ordered by MVV-LVA, and a centipawn evaluation that adds an endgame mop-up term.

![Play against the engine](docs/demo.png)

## Highlights

- **Minimax and alpha-beta.** White maximizes and Black minimizes to a fixed depth. Alpha-beta stops a branch once `beta <= alpha`. Without quiescence, the depth-3 tests match minimax's score and visit fewer nodes.
- **MVV-LVA move ordering.** Captures are searched first, most valuable victim then least valuable attacker, so cutoffs happen sooner.
- **Quiescence.** At depth 0 the search can keep following captures instead of scoring a position in the middle of a trade.
- **Centipawn evaluation.** Material is pawn 100, knight 300, bishop 300, rook 500, queen 900, king 1,000,000. In a simplified endgame a mop-up bonus pushes the enemy king to the edge.
- **Tests and a browser UI.** 13 tests cover legality, tactics, score agreement, node counts, and quiescence. A Flask page lets you play White against depth-3 search.

## Results

One run of `python bench.py` at depth 3. Node counts come from the search. Times are this machine only.

| Position | Search | Time (s) | Nodes | Score | Move |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Start | minimax | 1.3157 | 9,323 | 0 | g1h3 |
| Start | alphabeta | 0.0767 | 581 | 0 | g1h3 |
| Middlegame | minimax | 5.6182 | 31,506 | 100 | c4b5 |
| Middlegame | alphabeta, unordered | 0.3943 | 1,855 | 100 | c4b5 |
| Middlegame | alphabeta, MVV-LVA | 0.2925 | 1,483 | 100 | c4b5 |
| Middlegame | alphabeta, MVV-LVA + quiescence | 0.7235 | 3,279 | 0 | c4d5 |

Alpha-beta searches 581 nodes instead of 9,323 from the start (93.8% fewer) and 1,855 instead of 31,506 in the middlegame (94.1% fewer), MVV-LVA ordering trims that middlegame search to 1,483 nodes, and the quiescence line rises to 3,279 because it follows captures past depth 3 (on this position the score goes from +100 to 0).

## How it works

**Evaluation.** `eval` sums piece values from White's side and multiplies by 100, so a pawn is 100 centipawns. The unscaled values are pawn 1, knight 3, bishop 3, rook 5, queen 9, and king 10000. If one side is ahead by 5 or more on that unscaled scale and the other has only a king and pawns, a bonus is added for the enemy king's distance from d4, d5, e4, and e5, for the two kings being close, and for the enemy king having few legal moves. Material alone is flat in king and rook versus king, so the search otherwise has no reason to walk the king to the edge.

**Search.** Minimax expands legal moves to a caller-chosen depth. Checkmate is -10000 when White is to move and +10000 when Black is to move. Stalemate, insufficient material, a claimable draw, and any other finished game score 0. Those checks happen before the depth limit. Alpha-beta uses the same bounds and prunes once `beta <= alpha`. With the same leaf score, the tests at depth 3 show that this matches minimax. The value can change when quiescence replaces the leaf, as in the table above.

**Move ordering.** `ordered=True` plays captures before quiet moves. Captures are sorted by victim value descending, then attacker value ascending. An en passant capture counts as a pawn. Putting a high-value capture first makes an earlier beta cutoff more likely. On the middlegame position that drops alpha-beta from 1,855 nodes to 1,483. Non-captures stay in generation order.

**Quiescence.** With `quiesce=True`, a depth-0 node does not stop on the static score. The side to move may stand pat on `eval`, and otherwise only captures are searched, with the same alpha-beta window. That avoids treating a capture as won material when the recapture is the next ply. A depth-1 test on the middlegame position takes a pawn and scores +100 with quiescence off, and plays a non-capture scored 0 with it on. Checks that are not captures are not extended.

## Quickstart

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run the tests (13 passed in this run):

```bash
pytest -q
```

Run the benchmark:

```bash
python bench.py
```

Play in the browser:

```bash
python app.py
```

Open [http://localhost:5001](http://localhost:5001). The app listens on port 5001. On macOS, port 5000 is commonly taken by the ControlCenter AirPlay Receiver, which can accept traffic meant for this process.

You play White and drag pieces. An illegal drop snaps back. Every promotion is to a queen. After your move, the server runs alpha-beta at depth 3 with move ordering and quiescence, then replies. The panel shows the engine move, the search score, nodes visited, and think time in milliseconds. **New game** resets the board.

## Project structure

```text
chess-ai-engine/
├── engine/
│   ├── __init__.py        # Exports eval, minimax, alphabeta, order_moves
│   ├── eval.py            # Centipawn material evaluation and endgame mop-up
│   └── search.py          # Minimax, alpha-beta, MVV-LVA ordering, quiescence
├── tests/
│   ├── __init__.py
│   └── test_engine.py     # Scores, pruning, quiescence, and an endgame mate
├── templates/
│   └── index.html         # Board UI (chessboard.js and chess.js)
├── app.py                 # Flask: GET / serves the board, POST /move replies
├── bench.py               # Depth-3 timing of minimax, alpha-beta, ordering, quiescence
├── requirements.txt       # python-chess, chess, pytest, Flask
└── README.md
```

## Known limitations

- The browser and `bench.py` always search to depth 3. Nothing adjusts depth from a clock.
- At depth 3 the browser can shuffle in some endgames. The king-and-rook test mates within 40 moves by searching a board with no earlier game history, and by searching one ply deeper when a move would repeat a position for the third time. The browser also builds its board from the current FEN, so it has no earlier history, but it always stays at depth 3 and will play the repeating move. A deeper search, or iterative deepening that handles repetition at the root, is what avoids the shuffle.
- Outside the mop-up endgame the score is material only, so moves that lead to the same material tie. The search keeps the first move that reaches the best score.
- Quiescence follows captures only, so a check or other quiet move on the horizon is still cut off.
- Checkmate is a flat ±10000. A mate in one and a longer mate inside the horizon get the same score, and the earlier move in the list is kept.

## Next steps

- Iterative deepening with a per-move time limit.
- An MCTS engine.
- An engine-versus-engine match script, alpha-beta against MCTS, with win, draw, and loss counts.
- A small learned evaluation function.

## Why I built this

<!-- Jonathan writes this -->
