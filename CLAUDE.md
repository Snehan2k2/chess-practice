# Chess Practice

Browser drills for practising chess endings against an opponent that always plays the best move.

## Drills
- Each drill is one self-contained HTML file in the repo root, named after the ending (e.g. `king-rook-vs-king.html`).
  No build step, no external files or CDNs: it must work when opened by double-click.
- The UI is just the board. No extra panels or controls during play.
- The opponent must play perfectly. For small endings, build a full tablebase in the page by working backwards from
  every checkmate (see `king-queen-vs-king.html`), not a guess or heuristic.
- When you add a drill, add it to the table in `README.md`.

## README language
- Write `README.md` in simple, straightforward, brief language.
- Short sentences and plain words. If a chess or technical term is needed, explain it in a few words.
