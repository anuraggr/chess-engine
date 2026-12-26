# snowfish ♟️

A chess engine written from scratch in Go. No libraries for board representation or move generation, everything is handcrafted, from bitboards to search.

It's currently rated around **~2000** on Lichess and plays 24/7 as a bot. I'd love for you to challange it (while its still online burning through my aws credit)

**→ [Challenge it on Lichess](https://lichess.org/@/snowfishBot)**

<p align="center">
  <img src="assets/lichess-rapid-stats.png" width="820" alt="snowfishBot rapid statistics on Lichess">
</p>
<p align="center"><i>Rapid rating 2061, better than 96.4% of rapid players, over 1,936 rated games.</i></p>

<p align="center">
  <img src="assets/lichess-rating-history.png" width="820" alt="snowfishBot rating history on Lichess">
</p>
<p align="center"><i>Rating history across bullet, blitz, and rapid, with over 41 days of playing time.</i></p>

---

## Why?

I wanted to really understand how chess engines work under the hood. Not just the search and eval, but the nitty-gritty stuff — bitboard manipulation, Zobrist hashing, move encoding. So instead of using an existing library, I built the whole thing myself.

## Architecture

The engine is a single Go package with a pretty straightforward layout:

```
main.go        — entry point, starts the UCI loop
board.go       — bitboard-based board representation
moveGen.go     — pseudo-legal move generation + legality filtering
search.go      — iterative deepening, alpha-beta, quiescence search
eval.go        — static evaluation with PSTs, pawn structure, king safety
uci.go         — UCI protocol handler (works with any UCI-compatible GUI)
tt.go          — transposition table (hash table for positions)
zobrist.go     — Zobrist hashing, Polyglot-compatible
book.go        — Polyglot opening book support
```

### Board Representation

The board uses **bitboards** — 64-bit integers where each bit maps to a square. There's a bitboard for each color and each piece type. This makes things like attack generation, pin detection, and move legality checks really fast since they boil down to a few bitwise operations.

Move make/unmake is done in-place with an undo stack, so there's zero allocation during search. The `MoveList` buffers are also statically sized (256 moves max) to avoid any heap pressure.

### Move Generation

Moves are generated pseudo-legally and then filtered for legality (does the move leave our king in check?).

- **Knights & Kings**: Precalculated lookup tables — just index by square.
- **Pawns**: Handles single pushes, double pushes, captures, en passant, and all four promotion types.
- **Sliding pieces** (Bishop, Rook, Queen): Classical ray approach. Precomputed rays in 8 directions per square, with blocker detection using `TrailingZeros64` / `LeadingZeros64`.
- **Castling**: Full legality checks — path clear, not through check, rights intact.

## Search

The heart of the engine. Uses **Negamax with Alpha-Beta pruning** wrapped in **Iterative Deepening**.

What's implemented:

- **Quiescence Search** — extends the search on captures/promotions at leaf nodes to avoid the horizon effect. Uses a stand-pat cutoff.
- **Null Move Pruning** — skips a turn to see if the position is so good we can still get a beta cutoff. R=2 reduction, kicks in at depth ≥ 3, disabled when in check.
- **Late Move Reductions (LMR)** — moves searched later in the list (after the first ~4) are searched at reduced depth. If they surprise us, we re-search at full depth. Reduction goes up to 2 plies for moves deep in the list.
- **Check Extensions** — adds an extra ply when the side to move is in check, so we don't miss tactics.
- **Killer Moves** — stores quiet moves that caused beta cutoffs, two per ply.
- **History Heuristic** — tracks which quiet moves tend to be good across the whole search tree.
- **PV Tracking** — maintains the principal variation line across iterations for move ordering.

### Move Ordering

Good move ordering is what makes alpha-beta actually fast. Current priority:

1. TT move (best move from transposition table)
2. Promotions (weighted by piece value)
3. Captures (MVV-LVA — capture the most valuable piece with the least valuable attacker)
4. Killer moves
5. Quiet moves (ordered by history heuristic scores)

### Time Management

For timed games, the engine allocates time per move based on remaining time and increment, with a safety cap. It checks the clock every 1024 nodes and can abort mid-search if time runs out, returning the best move found so far from iterative deepening.

## Evaluation

The eval function returns a score in centipawns from the side-to-move's perspective.

- **Material**: Pawn=100, Knight=320, Bishop=330, Rook=500, Queen=900
- **Piece-Square Tables**: Every piece type has a positional bonus/penalty table. Knights want to be central, rooks want open files, kings want to hide in the middlegame and centralize in the endgame.
- **Tapered Eval**: Blends middlegame and endgame scores based on remaining material. So the king PST smoothly transitions from "stay castled" to "get active" as pieces come off.
- **Pawn Structure**: Penalties for doubled and isolated pawns, bonuses for passed pawns (scaled by how far advanced they are).
- **Bishop Pair**: Small bonus for having both bishops.
- **Rook on Open/Semi-Open Files**: Bonus when rooks aren't blocked by friendly pawns.
- **King Safety**: Pawn shield evaluation — checks for pawns in front of the king.
- **Mobility**: Counts attacked squares for knights, bishops, rooks, and queens.
- **Tempo**: Small bonus for having the move.

## Opening Book

Uses a **Polyglot** `.bin` opening book (`Titans.bin`). Lookups are done via binary search on the Zobrist key, and when multiple book moves exist, it picks one randomly weighted by the Polyglot weights.

The Zobrist keys for book lookups follow the Polyglot spec exactly, which is separate from the engine's internal Zobrist keys used for the transposition table.

## Transposition Table

A fixed-size hash table (default 16MB, resizable via UCI `setoption`) that caches search results. Each entry stores the Zobrist key, best move (packed into 16 bits), score, depth, and node type (exact / alpha / beta).

Uses a depth-preferred replacement scheme and adjusts mate scores for ply distance when storing/retrieving.

## Building & Running

```bash
go build -o snowfish
./snowfish
```

This starts the UCI interface. Hook it up to any UCI-compatible GUI (Arena, CuteChess, Banksia, etc.) or a Lichess bot bridge.

### CLI flags

- Default: starts UCI mode
- `--self-play`: engine plays itself at depth 5 (useful for sanity checks)
- `--debug`: runs tactical analysis at high depth for debugging blunders

## Running Tests

```bash
go test ./... -v
go test -bench=. ./...
```

There's a decent test suite, perft tests for move generation correctness, eval sanity checks, search tests, TT benchmarks, and Zobrist collision tests.

## What's Next

There's always more to squeeze out. Some things I'm looking at:

- Magic bitboards for sliding piece generation
- Better LMR tuning
- Aspiration windows
- Syzygy endgame tablebases
- NNUE eval (maybe, someday)

---

Built by [Anurag](https://lichess.org/@/snowfishBot).
