# Chess Practice

Small browser drills for practising chess: basic checkmates against an opponent that **always plays the best defence**,
and the opening traps every beginner should know.
No install and no chess engine: each drill is a single HTML file you open in your browser.

## Checkmate drills

| File | You have | Opponent has | Starting positions |
|---|---|---|---|
| [`king-queen-vs-king.html`](king-queen-vs-king.html) | King + Queen | King | need 7+ moves to mate (longest possible: 10) |
| [`king-rook-vs-king.html`](king-rook-vs-king.html) | King + Rook | King | need 12+ moves to mate (longest possible: 16) |

Also: the **[Trap Trainer](#trap-trainer)** for opening traps.

## How to play the checkmate drills

1. Download or clone the repo, then double-click a drill to open it in your browser.
   ```bash
   git clone https://github.com/Snehan2k2/chess-practice.git
   ```
2. You play White. Click a piece and then a square, or drag it. Dots show where it can go.
3. The game ends on **checkmate**, **stalemate** (a draw), **losing your queen/rook**, or **50 moves** without mate.
4. After a checkmate or stalemate, pick a replay of your starting position to compare with:
   - **Engine line**: the fastest possible mate.
   - **Human technique**: how a strong player would do it, using the standard methods
     (shrink the box around the king, bring your own king up, then mate). Each move shows why it was played.

| Key / click | Does |
|---|---|
| **E** or green button | Replay the engine line |
| **H** or blue button | Replay the human technique |
| **R** | Retry the same position |
| **N**, or click the board after a game | New position |

## How the opponent plays perfectly

With only three pieces on the board there are just 262,144 ways to place them, few enough to check every one.

When the page loads (in about 0.2 seconds), it starts from every checkmate and works **backwards**, labelling each
position with exactly how many moves are left until mate. On its turn, the black king looks at its options and picks
the one where mate is furthest away. There is no guessing involved, so its defence can't be beaten.
This kind of complete table is called an *endgame tablebase*.

## How the human technique is played

The **box** is the area the black king can still walk in. Your queen or rook fences it in.

**King + Queen**
1. Shrink the box with the queen alone. The classic pattern: keep the queen a knight's move away from the king and
   follow it. Your king waits (it only helps if the queen has nothing useful to do).
2. Once the king is stuck on the edge, the queen stops moving, or it's stalemate.
3. Now bring your king up, then mate on the edge.

**King + Rook** (the "box method")
1. Cut the king off with the rook, on the far side from your own king.
2. Shrink the box, but only if the rook stays safe: protected by your king, or 3+ squares from the black king.
3. If the box can't shrink, bring your king closer.
4. If the black king attacks the rook, move it to the far end of the same line. The box stays the same.

**Both**: walk the king the short way (diagonal steps count as one), always play a mate you can see within 4 moves, never hang your piece, never stalemate, and don't repeat
a position. The page checks the mates, hanging and stalemate with the table, like a strong player who sees them.

## Trap Trainer

[`trap-trainer.html`](trap-trainer.html) teaches 10 common opening traps: Fool's mate, Scholar's mate, the Fried Liver,
Légal's mate, the Blackburne Shilling, the Damiano punishment, the Englund Gambit, the Elephant trap, the Stafford Gambit
and Noah's Ark.

The main page lists every trap. Each trap has up to three drills:
- **Attack**: set the trap and win.
- **Defend**: spot the trap and don't fall for it.
- **When it fails**: the opponent defends well, so you switch to normal play.

You play one side and the page plays the other. Every move comes with a short reason.
- A wrong move counts as a mistake. If it's a known blunder, the page plays out how it gets punished, then takes it back.
- Miss twice and the piece to move lights up. Miss three times and the move is shown.
- A good move that isn't the one the drill teaches doesn't count as a mistake.

A run with no mistakes adds a dot, and a run with mistakes takes one away. Three dots means learned.
**Practise your weakest drill** picks the drill with the fewest dots. Progress is saved in your browser.

| Key | Does |
|---|---|
| **H** | Hint (counts as a mistake) |
| **R** | Restart the drill |
| **N** | Next drill, once you finish |
| **Esc** | Back to the list of traps |

The trap lines are written by hand. A script checks every one with the page's own chess rules: each move is legal,
and each mate really is mate.

---

Piece drawings are based on Colin M.L. Burnett's chess set (CC BY-SA 3.0).
