# ♟️ Design Chess

> **Goal:** model a chess board and pieces so that each piece knows its own movement rules, the board validates moves (blocked paths, captures, friendly-fire), and the design stays open to new rules — without a giant `switch` on piece type.

Chess is the canonical **polymorphism** interview. The wrong design is one `Piece` class with a `switch(type)` inside `isValidMove`. The right design gives **each piece its own move rule** behind a common interface — so adding a new piece (or a fairy-chess variant) means writing one class, not editing a monster function. That's the **Strategy/Template** idea baked into a class hierarchy.

---

## 📖 Tiny Glossary (read first, 60 seconds)

| Term | Plain meaning |
|------|---------------|
| **Board** | 8×8 grid; each cell holds a piece or is empty. |
| **Piece** | A chessman with a color and its own movement rule. |
| **Pos** | A `(row, col)` coordinate, 0–7. |
| **Path clear** | No piece sits *between* source and destination (rooks/bishops/queens need this). |
| **Capture** | Moving onto an enemy-occupied square. |
| **Friendly fire** | Illegally moving onto your *own* piece (always rejected). |

One sentence: **the board does generic checks (occupancy, path, friendly-fire); each piece does its own geometry check via a virtual `canMove`.**

---

# LEVEL 1 — Beginner: why not one big `if/switch`?

The naive version:

```cpp
bool canMove(Piece p, ...) {
    if (p.type == ROOK)   { /* rook rules */ }
    else if (p.type == KNIGHT) { /* knight rules */ }
    else if (p.type == BISHOP) { /* ... */ }
    // ...grows forever
}
```

Every new piece edits this function (violates Open/Closed), and the rules for all six pieces tangle together. The fix: make `Piece` an abstract base with a virtual `canMove`, and let each piece subclass answer for itself.

```mermaid
flowchart LR
    M[move from->to] --> B[Board: generic checks]
    B --> P[Piece.canMove: geometry]
    P --> R{legal?}
    R -- yes --> X[execute move]
    R -- no --> N[reject]
```

**Reading the diagram.** A move goes through two gates. The **board** does checks common to *all* pieces: is there a piece to move? is the destination your own piece (friendly fire)? Then it asks the **piece itself** whether the geometry is legal (a rook checks "straight + path clear", a knight checks "L-shape"). Splitting "generic rules" (board) from "piece-specific geometry" (piece) is the whole design.

---

# LEVEL 2 — Intermediate: the piece hierarchy

```mermaid
classDiagram
    class Piece {
      <<abstract>>
      #Color color
      +symbol() char
      +canMove(from, to, board) bool
    }
    class Rook
    class Knight
    class King
    class Board {
      +at(r, c) Piece
      +pathClear(from, to) bool
      +move(from, to) bool
    }

    Piece <|-- Rook
    Piece <|-- Knight
    Piece <|-- King
    Board o--> Piece : 8x8 cells own
    Board ..> Piece : asks canMove
```

**Reading the diagram.** Legend: `<|--` = inheritance (is-a), `o-->` = owns, `..>` = calls.

- `Piece <|-- Rook/Knight/King`: each concrete piece **is a** `Piece` and overrides `canMove` with its own geometry. This is the polymorphism that replaces the `switch`.
- `Board o--> Piece`: the board **owns** the pieces (each cell holds a `unique_ptr<Piece>` or is empty).
- `Board ..> Piece`: during `move`, the board **asks** the piece `canMove(...)` — it doesn't know or care *which* piece; it trusts the virtual call. Add a `Bishop` tomorrow and `Board::move` never changes.

## What each layer checks

| Check | Who does it | Example |
|-------|-------------|---------|
| Is there a piece to move? | Board | empty source → reject |
| Friendly fire? | Board | destination has same-color piece → reject |
| Is the geometry legal? | Piece | rook: straight line; knight: L |
| Is the path blocked? | Piece (via `Board::pathClear`) | rook: no piece between |
| Capture? | Board | destination has enemy → allowed, remove it |

**Why this split?** Occupancy and friendly-fire are identical for *every* piece, so they live once in the board. Geometry differs per piece, so it lives in each subclass. Knights *ignore* path-blocking (they jump), which is exactly why path-checking belongs inside each piece's `canMove`, not in the board's generic checks.

### Patterns angle

| Requirement | Pattern |
|-------------|---------|
| "Each piece moves differently" | **Polymorphism / Strategy** (per-piece `canMove`) |
| "Create the right piece from a letter/type" | **Factory** |
| "Undo / replay moves, record PGN" | **Command** / Memento |
| "Whose turn, check/checkmate phase" | **State** |
| "Highlight legal moves in a UI" | **Observer** |

---

# LEVEL 3 — Advanced: a runnable implementation

We model `Rook`, `Knight`, and `King` (enough to show the three move-rule shapes: sliding-with-path, jumping, and single-step). The board does generic checks; each piece does geometry. The demo runs valid moves, a capture, and several illegal moves.

```cpp
#include <iostream>
#include <string>
#include <memory>
#include <cmath>

enum class Color { White, Black };

struct Pos { int r, c; };

class Board;   // forward declaration (pieces take a Board&)

// ---------- Piece hierarchy: each piece owns its move rule ----------
class Piece {
protected:
    Color color_;
public:
    explicit Piece(Color c): color_(c) {}
    Color color() const { return color_; }
    virtual char symbol() const = 0;                          // uppercase = White
    virtual bool canMove(Pos from, Pos to, const Board& b) const = 0;
    virtual ~Piece() = default;
};

class Board {
    std::unique_ptr<Piece> grid[8][8];
public:
    Piece* at(int r, int c) const { return grid[r][c].get(); }
    void put(int r, int c, std::unique_ptr<Piece> p) { grid[r][c] = std::move(p); }

    // True if every square strictly between from and to is empty (straight or diagonal).
    bool pathClear(Pos from, Pos to) const {
        int dr = (to.r > from.r) - (to.r < from.r);           // -1, 0, or +1
        int dc = (to.c > from.c) - (to.c < from.c);
        int r = from.r + dr, c = from.c + dc;
        while (r != to.r || c != to.c) {
            if (grid[r][c]) return false;
            r += dr; c += dc;
        }
        return true;
    }

    // Validate then execute. Generic checks here; geometry delegated to the piece.
    bool move(Pos from, Pos to) {
        Piece* p = at(from.r, from.c);
        if (!p) { std::cout << "  no piece at (" << from.r << "," << from.c << ")\n"; return false; }
        Piece* dest = at(to.r, to.c);
        if (dest && dest->color() == p->color()) {            // friendly fire
            std::cout << "  illegal: " << p->symbol() << " can't capture own side\n"; return false;
        }
        if (!p->canMove(from, to, *this)) {                   // ask the piece
            std::cout << "  illegal move for " << p->symbol()
                      << " (" << from.r << "," << from.c << ")->(" << to.r << "," << to.c << ")\n";
            return false;
        }
        bool capture = dest != nullptr;
        std::cout << "  " << p->symbol() << " (" << from.r << "," << from.c << ")->("
                  << to.r << "," << to.c << ")" << (capture ? " captures " : "")
                  << (capture ? std::string(1, dest->symbol()) : std::string()) << "\n";
        grid[to.r][to.c] = std::move(grid[from.r][from.c]);   // move (overwrites capture)
        return true;
    }
};

// ---------- Concrete pieces: each overrides canMove ----------
class Rook : public Piece {
public:
    explicit Rook(Color c): Piece(c) {}
    char symbol() const override { return color_==Color::White ? 'R' : 'r'; }
    bool canMove(Pos f, Pos t, const Board& b) const override {
        if (f.r != t.r && f.c != t.c) return false;           // must be a straight line
        return b.pathClear(f, t);                             // and nothing blocking
    }
};
class Knight : public Piece {
public:
    explicit Knight(Color c): Piece(c) {}
    char symbol() const override { return color_==Color::White ? 'N' : 'n'; }
    bool canMove(Pos f, Pos t, const Board&) const override {
        int dr = std::abs(f.r - t.r), dc = std::abs(f.c - t.c);
        return (dr==2 && dc==1) || (dr==1 && dc==2);          // L-shape; jumps, no path check
    }
};
class King : public Piece {
public:
    explicit King(Color c): Piece(c) {}
    char symbol() const override { return color_==Color::White ? 'K' : 'k'; }
    bool canMove(Pos f, Pos t, const Board&) const override {
        return std::abs(f.r - t.r) <= 1 && std::abs(f.c - t.c) <= 1 && !(f.r==t.r && f.c==t.c);
    }
};

int main() {
    Board b;
    b.put(4, 0, std::make_unique<Rook>(Color::White));
    b.put(4, 4, std::make_unique<Knight>(Color::Black));   // enemy target for the rook
    b.put(1, 0, std::make_unique<Knight>(Color::White));
    b.put(7, 4, std::make_unique<King>(Color::White));

    std::cout << "Rook slides along empty rank:\n";
    b.move({4,0}, {4,3});            // valid, no capture

    std::cout << "Rook tries a diagonal:\n";
    b.move({4,3}, {6,5});            // illegal (not straight)

    std::cout << "Rook captures the black knight:\n";
    b.move({4,3}, {4,4});            // valid capture

    std::cout << "Knight makes an L:\n";
    b.move({1,0}, {2,2});            // valid

    std::cout << "Knight tries a straight line:\n";
    b.move({2,2}, {4,2});            // illegal

    std::cout << "King steps one square:\n";
    b.move({7,4}, {6,4});            // valid

    std::cout << "King tries to leap:\n";
    b.move({6,4}, {6,7});            // illegal
}
```

**Output:**

```
Rook slides along empty rank:
  R (4,0)->(4,3)
Rook tries a diagonal:
  illegal move for R (4,3)->(6,5)
Rook captures the black knight:
  R (4,3)->(4,4) captures n
Knight makes an L:
  N (1,0)->(2,2)
Knight tries a straight line:
  illegal move for N (2,2)->(4,2)
King steps one square:
  K (7,4)->(6,4)
King tries to leap:
  illegal move for K (6,4)->(6,7)
```

### Dry run — polymorphism in action

1. **Rook (4,0)→(4,3):** board sees a piece, destination empty (no friendly fire), asks `Rook::canMove` → same row + `pathClear` (squares (4,1),(4,2) empty) → legal. Executed.
2. **Rook (4,3)→(6,5):** `Rook::canMove` sees `f.r≠t.r && f.c≠t.c` → not straight → false. Rejected. The *board* code didn't know rook rules; the piece answered.
3. **Rook (4,3)→(4,4):** destination holds a **black** knight (enemy). Board's friendly-fire check passes (different colors); `canMove` true (straight, path clear). `capture = true` → prints "captures n", knight removed.
4. **Knight (1,0)→(2,2):** `Knight::canMove` → dr=1, dc=2 → L-shape → legal. Note it would jump over pieces (no path check) — that rule lives *in the knight*, proving why path-checking can't be a generic board rule.
5. **Knight (2,2)→(4,2):** dr=2, dc=0 → not an L → rejected.
6. **King** steps one square (legal) but can't leap 3 columns (rejected) — single-step geometry in `King::canMove`.

The headline: `Board::move` is written **once** and never mentions Rook/Knight/King. Adding a `Bishop` is a new subclass — zero board changes. That's Open/Closed delivered by polymorphism.

### Scaling notes (toward full chess)

- **All six pieces + pawns.** Pawns are the fiddly one: forward-only, two-square first move, **diagonal-only capture**, en passant, promotion. They need board state (have-I-moved?) — a good case for per-piece state.
- **Check / checkmate.** A move is illegal if it leaves *your own* king in check. Validate by simulating the move and asking "is my king attacked?" — layer this on top of `canMove`.
- **Special moves.** Castling and en passant are board-level rules involving two pieces — model as `Command` objects.
- **Turn order + clock.** A `Game` wraps the board with whose-turn state (like Tic-Tac-Toe) and a chess clock.
- **Move generation / AI.** For an engine, generate all legal moves per piece and search (minimax + alpha-beta). The same `canMove` powers move generation.

---

# How this satisfies SOLID

- **S — Single Responsibility.** `Board` handles occupancy/path/capture; each `Piece` handles only its geometry.
- **O — Open/Closed.** Add `Bishop`/`Queen`/`Pawn` as new subclasses — `Board::move` is untouched.
- **L — Liskov.** Every `Piece` subtype is usable wherever a `Piece` is expected; the board calls `canMove` uniformly.
- **I — Interface Segregation.** `Piece` exposes just `symbol` and `canMove`.
- **D — Dependency Inversion.** `Board` depends on the `Piece` abstraction, never on concrete piece types.

---

# Interview Q&A bank

**Q1. How do you avoid a giant `switch(pieceType)`?**
Make `Piece` abstract with a virtual `canMove`; each piece subclass implements its own rule. Polymorphism replaces the switch.

**Q2. Why does path-checking live in the piece, not the board?**
Because knights *ignore* blocking (they jump) while rooks/bishops don't. The "do I need a clear path?" rule is piece-specific.

**Q3. What checks belong on the board?**
Generic ones shared by all pieces: a piece exists at the source, the destination isn't your own piece (friendly fire), and executing the capture.

**Q4. How do you add a new piece type?**
Write one subclass implementing `symbol` and `canMove`. No existing code changes (Open/Closed).

**Q5. Where do check/checkmate go?**
A layer above `canMove`: simulate the move, then test whether your king is attacked; reject if so.

**Q6. How would you support undo and PGN replay?**
Represent each move as a Command (or snapshot with Memento) so you can pop to undo and serialise to replay.

**Q7. Why pass `Board&` into `canMove`?**
Sliding pieces need to see what's between source and destination (path) and what's on the destination — that's board state.

---

# Pitfalls & curveballs

- **One God `Piece` with a type switch.** The exact anti-pattern; use subclasses.
- **Path-checking knights.** Knights jump — don't apply `pathClear` to them.
- **Forgetting friendly fire.** A piece may never land on its own color; check before geometry.
- **Pawn shortcuts.** Pawns capture *diagonally* but move *straight* — don't reuse one rule for both.
- **Ignoring "leaves king in check".** A geometrically-legal move can still be illegal; validate king safety separately.

---

# Exercises

**Beginner**
1. Add a `Bishop` (diagonal + path clear) and a `Queen` (rook OR bishop).
2. Add a `print()` that renders the 8×8 board.

**Intermediate**
3. Add a `Pawn` with forward move, two-square first move, and diagonal capture.
4. Wrap the board in a `Game` that enforces alternating White/Black turns.

**Advanced**
5. Add check detection: reject any move that leaves your own king attacked.
6. Implement undo via Command objects and export the game in PGN-like notation.

---

# 📚 References / further reading
- *Design Patterns* (GoF) — Strategy/Template Method (per-piece rules), Factory, Command, State.
- *Effective C++* (Meyers) — polymorphism and virtual dispatch best practices.
- Chess Programming Wiki — move generation, board representation, and check detection.

---

# ✅ Takeaways
- **Each piece owns its move rule** via a virtual `canMove` — polymorphism kills the `switch`.
- The **board** does generic checks (occupancy, friendly-fire, capture); the **piece** does geometry (and path, since knights differ).
- Adding a piece = **one subclass**, zero board edits (Open/Closed).
- Full chess layers **check/checkmate, special moves, and turns** on top of this skeleton.

➡ Next: [Snake & Ladder](./19_Snake_And_Ladder.md)
