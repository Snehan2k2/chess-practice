# Chess Practice

Small browser drills for practising basic checkmates against an opponent that **always plays the best defence**.
No install and no chess engine: each drill is a single HTML file you open in your browser.

## The drills

| File | You have | Opponent has | Starting positions |
|---|---|---|---|
| [`king-queen-vs-king.html`](king-queen-vs-king.html) | King + Queen | King | need 7+ moves to mate (longest possible: 10) |
| [`king-rook-vs-king.html`](king-rook-vs-king.html) | King + Rook | King | need 12+ moves to mate (longest possible: 16) |

## How to play

1. Download or clone the repo, then double-click a drill to open it in your browser.
   ```bash
   git clone https://github.com/Snehan2k2/chess-practice.git
   ```
2. You play White. Click a piece and then a square, or drag it. Dots show where it can go.
3. The game ends on **checkmate**, **stalemate** (a draw), **losing your queen/rook**, or **50 moves** without mate.
4. After a checkmate or stalemate, the board replays the **perfect game** from your starting position, so you can compare.

| Key / click | Does |
|---|---|
| **P** or ▶ button | Replay the perfect game again |
| **R** | Retry the same position |
| **N**, or click the board after a game | New position |

## How the opponent plays perfectly

With only three pieces on the board there are just 262,144 ways to place them, few enough to check every one.

When the page loads (in about 0.2 seconds), it starts from every checkmate and works **backwards**, labelling each
position with exactly how many moves are left until mate. On its turn, the black king looks at its options and picks
the one where mate is furthest away. There is no guessing involved, so its defence can't be beaten.
This kind of complete table is called an *endgame tablebase*.

---

Piece drawings are based on Colin M.L. Burnett's chess set (CC BY-SA 3.0).
