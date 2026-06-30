# ⭕ Design Tic-Tac-Toe

> **Goal:** model a two-player 3×3 game — alternating turns, rejecting illegal moves, detecting a win (row/column/diagonal) or a draw — with a clean, extensible object design.

Tic-Tac-Toe is the "hello world" of game design interviews. It's small enough to finish, but it still exercises the core skills: a **board** abstraction, a **turn** loop, **win detection**, and a **game state machine**. The trick is to design it so the *same skeleton* scales up to Connect-4, Chess, or an AI opponent.

---

## 📖 Tiny Glossary (read first, 60 seconds)

| Term | Plain meaning |
|------|---------------|
| **Board** | The 3×3 grid of cells (`.` = empty, `X`, `O`). |
| **Player** | A name + a symbol (`X` or `O`). |
| **Move** | Placing your symbol on an empty cell. |
| **Turn** | Whose move it is; players alternate. |
| **Win line** | Three of the same symbol in a row, column, or diagonal. |
| **Game state** | `IN_PROGRESS` → `X_WON` / `O_WON` / `DRAW`. |

One sentence: **a game alternates players, validates each move against the board, and after every move checks for a win or a full board.**

---

# LEVEL 1 — Beginner: the nouns and the loop

Nouns → `Board`, `Player`, `Game`. Verbs → `place`, `move`, `winner`, `full`.

```mermaid
flowchart LR
    A[current player moves] --> B{valid cell?}
    B -- no --> A
    B -- yes --> C[place symbol]
    C --> D{win?}
    D -- yes --> E[game over: winner]
    D -- no --> F{board full?}
    F -- yes --> G[game over: draw]
    F -- no --> H[switch player]
    H --> A
```

**Reading the diagram.** This is the entire game loop. The current player picks a cell; if it's off-board or occupied, they retry (no turn lost). On a valid move we place the symbol, then ask two questions in order: **did this move win?** (three in a line) and, if not, **is the board full?** (draw). Only if neither is true do we switch players and loop. Notice the win/draw check happens *right after the move* — that's the natural place because only the just-placed symbol can create a new win.

### Why separate `Board` from `Game`?

`Board` knows *geometry* — what's a valid cell, is there a winning line. `Game` knows *rules of play* — whose turn it is, when the game ends. Splitting them means you can reuse `Board` for a different rule set (e.g. "first to lose" misère) or test win-detection in isolation.

---

# LEVEL 2 — Intermediate: relationships, state machine, extension points

## Class relationships

```mermaid
classDiagram
    class Game {
      -turn : int
      -status : string
      +move(r, c)
      +state() string
    }
    class Board {
      +place(r, c, sym) bool
      +winner() char
      +full() bool
      +print()
    }
    class Player { +string name; +char sym }

    Game o--> Board : owns
    Game o--> Player : two players
```

**Reading the diagram.** Legend: `o-->` = owns/has-a.

- `Game o--> Board`: the game **owns** one board and delegates all geometry to it (`place`, `winner`, `full`).
- `Game o--> Player`: the game **owns** the two players and tracks `turn` (an index, flipped with `turn = 1 - turn`).
- `Game` holds the `status` — the game-over state machine. `Board` stays pure geometry; it never knows about turns or game-over.

## The game state machine

```mermaid
stateDiagram-v2
    [*] --> IN_PROGRESS
    IN_PROGRESS --> X_WON : X completes a line
    IN_PROGRESS --> O_WON : O completes a line
    IN_PROGRESS --> DRAW : board full, no winner
    X_WON --> [*]
    O_WON --> [*]
    DRAW --> [*]
```

**Reading the diagram.** The game starts `IN_PROGRESS` and ends in exactly one of three terminal states. Once terminal, further moves are rejected (the code prints "game over"). Modelling the outcome as an explicit `status` — rather than scattered booleans like `xWon`, `gameOver` — keeps the end-conditions in one place and makes "is the game over?" a single check.

### Patterns angle

Tic-Tac-Toe is simple, but the extension points are where patterns enter:

| Requirement | Pattern |
|-------------|---------|
| "Human vs AI vs random player" | **Strategy** (a `MoveStrategy` per player) |
| "Game outcome / phase" | **State** (status machine) |
| "Announce moves / redraw UI" | **Observer** |
| "Make boards of size N, or other games" | **Factory / Builder** |
| "Undo / replay moves" | **Command** / Memento |

---

# LEVEL 3 — Advanced: a runnable implementation

The program plays a scripted game where Alice (`X`) completes the **top row** to win; the final move after game-over is correctly ignored.

```cpp
#include <iostream>
#include <vector>
#include <string>

class Board {
    std::vector<std::vector<char>> grid;
public:
    Board(): grid(3, std::vector<char>(3, '.')) {}

    bool place(int r, int c, char sym) {
        if (r < 0 || r > 2 || c < 0 || c > 2 || grid[r][c] != '.') return false;  // off-board or taken
        grid[r][c] = sym; return true;
    }

    char winner() const {
        for (int i = 0; i < 3; ++i) {
            // row i
            if (grid[i][0] != '.' && grid[i][0]==grid[i][1] && grid[i][1]==grid[i][2]) return grid[i][0];
            // column i
            if (grid[0][i] != '.' && grid[0][i]==grid[1][i] && grid[1][i]==grid[2][i]) return grid[0][i];
        }
        // diagonals
        if (grid[0][0] != '.' && grid[0][0]==grid[1][1] && grid[1][1]==grid[2][2]) return grid[0][0];
        if (grid[0][2] != '.' && grid[0][2]==grid[1][1] && grid[1][1]==grid[2][0]) return grid[0][2];
        return '.';   // no winner yet
    }

    bool full() const {
        for (auto& row : grid) for (char c : row) if (c == '.') return false;
        return true;
    }

    void print() const {
        for (auto& row : grid) {
            std::cout << "   ";
            for (char c : row) std::cout << c << ' ';
            std::cout << "\n";
        }
    }
};

struct Player { std::string name; char sym; };

class Game {
    Board board;
    Player players[2];
    int turn = 0;                       // index into players
    std::string status = "IN_PROGRESS";
public:
    Game(Player x, Player o) { players[0] = x; players[1] = o; }
    const std::string& state() const { return status; }

    void move(int r, int c) {
        if (status != "IN_PROGRESS") { std::cout << "game over\n"; return; }
        Player& p = players[turn];
        if (!board.place(r, c, p.sym)) {
            std::cout << p.name << " -> (" << r << "," << c << ") INVALID, retry\n";
            return;                     // illegal move: same player tries again
        }
        std::cout << p.name << " plays " << p.sym << " at (" << r << "," << c << ")\n";

        char w = board.winner();
        if (w != '.') {
            status = (w == players[0].sym) ? "X_WON" : "O_WON";
            board.print();
            std::cout << p.name << " wins! (" << status << ")\n";
            return;
        }
        if (board.full()) {
            status = "DRAW";
            board.print();
            std::cout << "It's a draw.\n";
            return;
        }
        turn = 1 - turn;                // switch player
    }
};

int main() {
    Game game({"Alice", 'X'}, {"Bob", 'O'});

    game.move(0, 0);   // X
    game.move(1, 0);   // O
    game.move(0, 1);   // X
    game.move(1, 1);   // O
    game.move(0, 2);   // X completes the top row -> X wins
    game.move(2, 2);   // ignored: game already over
    std::cout << "Final state: " << game.state() << "\n";
}
```

**Output:**

```
Alice plays X at (0,0)
Bob plays O at (1,0)
Alice plays X at (0,1)
Bob plays O at (1,1)
Alice plays X at (0,2)
   X X X 
   O O . 
   . . . 
Alice wins! (X_WON)
game over
Final state: X_WON
```

### Dry run — follow the turns

1. `turn = 0` → Alice (`X`). `move(0,0)` places X, no win, switch → `turn = 1`.
2. Bob (`O`) `move(1,0)` → places O, no win, switch.
3. Alice `move(0,1)` → X; board top row is `X X .`, no win yet.
4. Bob `move(1,1)` → O; middle row `O O .`.
5. Alice `move(0,2)` → completes top row `X X X`. `winner()` returns `X` → status `X_WON`, board printed, "Alice wins!". **No turn switch** (we returned early).
6. `move(2,2)` → status isn't IN_PROGRESS → prints "game over" and does nothing. The state machine protects the finished game.
7. Final state: `X_WON`.

The key correctness points: illegal moves **don't** advance the turn, and the win check runs **immediately after** placing — because only the just-placed symbol can form a new line.

### Scaling notes (toward bigger games)

- **N×N boards / Connect-K.** Generalise win-detection to "K in a line from the last move" — only check the 4 directions through the placed cell, which is O(K) instead of scanning the whole board.
- **AI opponent.** Make each player a `MoveStrategy`: `HumanInput`, `RandomMove`, or `Minimax`. The game loop calls `strategy.chooseMove(board)` — Tic-Tac-Toe is small enough for perfect minimax.
- **Undo/replay.** Record moves as `Command` objects (or snapshot with Memento) to support undo and game replay.
- **Observers.** A `GameObserver` redraws a GUI or logs each move without the game knowing about the UI.

---

# How this satisfies SOLID

- **S — Single Responsibility.** `Board` = geometry/win-detection, `Game` = turn order + outcome, `Player` = identity.
- **O — Open/Closed.** Add a `MoveStrategy` (AI) or `GameObserver` (GUI) without editing `Board`/`Game` core.
- **L — Liskov.** Any `MoveStrategy` substitutes for a human; any board of the right interface works in `Game`.
- **I — Interface Segregation.** `Board` exposes a tight set (`place`, `winner`, `full`, `print`).
- **D — Dependency Inversion.** A `Game` could depend on a `MoveStrategy` abstraction rather than hard-coded human input.

---

# Interview Q&A bank

**Q1. Why split `Board` and `Game`?**
`Board` is reusable geometry/win-detection; `Game` owns turn order and end-conditions. Separation enables reuse and isolated testing.

**Q2. When do you check for a win?**
Immediately after each valid move — only the just-placed symbol can create a new line, so you don't rescan the whole board (in the generalised version).

**Q3. How do you handle an illegal move?**
`place` returns false; the game prints "invalid, retry" and does **not** switch turns, so the same player tries again.

**Q4. How would you add an AI opponent?**
Make each player a `MoveStrategy`; plug in `Minimax`. The game loop calls `chooseMove(board)` — no other change.

**Q5. How do you detect a draw?**
Board full with no winner. Check `full()` only after the win check fails.

**Q6. How does this scale to N×N or Connect-4?**
Parametrise the board size and check "K in a line through the last move" in the 4 directions — O(K) per move.

**Q7. How would you support undo?**
Model moves as Command objects (store cell + symbol) and pop the last to undo, or snapshot the board with Memento.

---

# Pitfalls & curveballs

- **Switching turns on an illegal move.** The offending player must retry; don't hand the turn to the opponent.
- **Checking win before placing.** Place first, then evaluate — the new symbol is what might win.
- **Scanning the whole board every move at scale.** For big boards, check only lines through the last move.
- **Booleans instead of a status.** `xWon`/`oWon`/`gameOver` flags drift out of sync; use one `status`.
- **Letting moves through after game-over.** Guard every `move` with the IN_PROGRESS check.

---

# Exercises

**Beginner**
1. Add a draw scenario to `main` and verify the `DRAW` output.
2. Print the board *before* each move so you can see the progression.

**Intermediate**
3. Add a `MoveStrategy` interface with `HumanInput` and `RandomMove`; let Bob be random.
4. Generalise win-detection to check only the 4 directions through the last-placed cell.

**Advanced**
5. Implement a `Minimax` strategy so the AI never loses; play it against random.
6. Add undo via Command objects and replay a finished game move-by-move.

---

# 📚 References / further reading
- *Design Patterns* (GoF) — State, Strategy, Command, Observer.
- Russell & Norvig, *AIMA* — Minimax and adversarial search (for the AI opponent).
- LeetCode 348 (Design Tic-Tac-Toe) — the O(1)-per-move win-detection trick.

---

# ✅ Takeaways
- Split **Board (geometry/win-detection)** from **Game (turns + outcome)**.
- Check for a win **right after** placing; check draw only if no win.
- Illegal moves **retry** without switching turns; a `status` state machine guards game-over.
- The same skeleton scales to **N×N, Connect-4, and AI players** via a `MoveStrategy`.

➡ Next: [Chess](./18_Chess.md)
