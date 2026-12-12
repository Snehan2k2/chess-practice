# Chess Practice

Browser drills for practising chess: endings against an opponent that always plays the best move, and opening traps.

## All drills
- Each drill is one self-contained HTML file in the repo root, named after what it practises (e.g. `king-rook-vs-king.html`).
  No build step, no external files or CDNs: it must work when opened by double-click.
- When you add a drill, add it to `README.md`.

## Endgame drills (`king-*-vs-king.html`)
- The UI is just the board. No extra panels or controls during play.
- The opponent must play perfectly. For small endings, build a full tablebase in the page by working backwards from
  every checkmate (see `king-queen-vs-king.html`), not a guess or heuristic.

## Trap Trainer (`trap-trainer.html`)
- One page: a hub listing every trap, and the drills, opened by URL hash (`#trap-id/drill-id`).
  The board sits next to a side panel with the moves and a short reason for each.
- The script has three sections, in order: `// ==== RULES ====` (full chess rules), `// ==== TRAPS ====` (the lines),
  `// ==== UI ====`.
- Trap lines are scripted by hand, so check every line with the RULES section before shipping: each move legal,
  `+`/`#` marks right, claimed mates really mate, alternative and "bad" moves legal, and each bad move's refutation legal.
  If RULES changes, re-check it with perft counts.
- Each trap has up to three drills: attack, defend, and when it fails.

## README language
- Write `README.md` in simple, straightforward, brief language.
- Short sentences and plain words. If a chess or technical term is needed, explain it in a few words.
