# 🐍 Design Snake & Ladder

> **Goal:** model an N-cell board with **snakes** (slide down) and **ladders** (climb up), players who roll a die and advance, the "must land exactly on the final cell" rule, and a turn loop that ends when someone wins.

Snake & Ladder is a deceptively good interview problem: it's a **board + dice + turn loop**, but it teaches you to model *jumps* as data (not `if` chains), to make the **dice pluggable** (so your tests are deterministic), and to handle edge rules (overshoot). It's the gentlest introduction to the same skeleton chess and Monopoly use.

---

## 📖 Tiny Glossary (read first, 60 seconds)

| Term | Plain meaning |
|------|---------------|
| **Board** | Cells `1..N` (here N=30 to finish fast; classic is 100). |
| **Ladder** | A jump *up*: land on cell X, climb to a higher cell. |
| **Snake** | A jump *down*: land on cell X, slide to a lower cell. |
| **Jump** | The unified concept: `start → destination` (ladder if dest>start, snake if dest<start). |
| **Dice** | Produces a roll 1–6 (real = random, test = scripted). |
| **Overshoot** | A roll that would pass the last cell — you stay put (must land *exactly*). |

One sentence: **roll, advance, resolve any jump at the landing cell, and the first to land exactly on N wins.**

---

# LEVEL 1 — Beginner: the board is just a jump table

The naive instinct is a pile of `if`s: `if (pos == 3) pos = 11; else if (pos == 19) pos = 5; …`. That's unmaintainable. Instead, store jumps as **data** — a map from start cell to destination:

```mermaid
flowchart LR
    R[roll die] --> A[advance pos]
    A --> J{jump at this cell?}
    J -- ladder --> U[climb up]
    J -- snake --> D[slide down]
    J -- none --> S[stay]
    U --> W{reached N?}
    D --> W
    S --> W
    W -- yes --> Win[win]
    W -- no --> T[next player]
    T --> R
```

**Reading the diagram.** One turn: roll, advance, then **resolve** the landing cell — if it's the foot of a ladder you go up, the head of a snake you go down, otherwise you stay. After resolving, check for a win; if not, pass the turn. Snakes and ladders are the *same* operation ("this cell sends you elsewhere"), differing only in direction — so one `jumps` map handles both.

### Why make the dice pluggable?

A real die is random — which makes your game **impossible to test** (output changes every run). By hiding the die behind a `Dice` interface, you can drop in a **scripted dice** that returns a fixed sequence, giving deterministic, verifiable output. Production uses a random implementation; tests use the scripted one. Same game code.

---

# LEVEL 2 — Intermediate: relationships and the rules

```mermaid
classDiagram
    class Dice { <<interface>> +roll() int }
    class ScriptedDice
    class RandomDice
    class Board { +addLadder(f,t); +addSnake(f,t); +resolve(pos) int; +target() int }
    class Game { +play() }
    class Player { +string name; +int pos }

    Dice <|.. ScriptedDice
    Dice <|.. RandomDice
    Game --> Dice : rolls
    Game o--> Board : plays on
    Game o--> Player : has players
```

**Reading the diagram.** Legend: `<|..` implements, `-->` association, `o-->` owns.

- `Game --> Dice`: the game **uses** a dice abstraction, not a concrete random generator. Swap `RandomDice` ↔ `ScriptedDice` freely (Strategy / Dependency Inversion).
- `Game o--> Board`: the game **plays on** one board, which owns the jump table and answers `resolve(pos)`.
- `Game o--> Player`: the game **owns** the players and rotates `turn`.
- `Board` keeps snakes and ladders in one `jumps` map — `resolve` looks up the landing cell and returns the (possibly jumped) final position.

### The "exact landing" rule

A subtle but classic edge case: if your roll would carry you *past* the final cell, you **don't move** — you must land exactly on N. In code:

```
next = pos + roll
if (next > N)  -> overshoot, stay put
else           -> move to next, then resolve jumps
```

Interviewers love asking about this because forgetting it lets players "win" by overshooting.

| Requirement | Pattern |
|-------------|---------|
| "Random vs deterministic dice" | **Strategy** (pluggable `Dice`) |
| "Snakes/ladders without `if` chains" | **Data-driven** jump table |
| "Whose turn / game-over" | **State** (turn index + win check) |
| "Announce moves / animate UI" | **Observer** |
| "Build boards/players from config" | **Factory / Builder** |

---

# LEVEL 3 — Advanced: a runnable implementation

We use a **scripted dice** so the output is reproducible, a small 30-cell board, and two players. Snakes and ladders live in one map; the exact-landing rule is enforced.

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <unordered_map>
#include <queue>

// ---------- Dice strategy ----------
struct Dice {
    virtual int roll() = 0;
    virtual ~Dice() = default;
};
// Deterministic dice for reproducible output (reads a scripted sequence).
struct ScriptedDice : Dice {
    std::queue<int> rolls;
    explicit ScriptedDice(std::vector<int> seq) { for (int r : seq) rolls.push(r); }
    int roll() override {
        if (rolls.empty()) return 1;
        int v = rolls.front(); rolls.pop(); return v;
    }
};

// ---------- Board: jumps stored as data ----------
class Board {
    int size;
    std::unordered_map<int,int> jumps;   // start cell -> destination
public:
    explicit Board(int n): size(n) {}
    void addLadder(int from, int to) { jumps[from] = to; }   // to > from
    void addSnake(int from, int to)  { jumps[from] = to; }   // to < from
    int target() const { return size; }

    int resolve(int pos) const {                             // apply jump if any
        auto it = jumps.find(pos);
        if (it == jumps.end()) return pos;
        bool ladder = it->second > pos;
        std::cout << "      " << (ladder ? "ladder up" : "snake down")
                  << " " << pos << " -> " << it->second << "\n";
        return it->second;
    }
};

struct Player { std::string name; int pos = 0; };

// ---------- Game: turn loop ----------
class Game {
    Board& board;
    Dice& dice;
    std::vector<Player> players;
    int turn = 0;
public:
    Game(Board& b, Dice& d, std::vector<std::string> names): board(b), dice(d) {
        for (auto& n : names) players.push_back({n, 0});
    }

    void play() {
        while (true) {
            Player& p = players[turn];
            int r = dice.roll();
            int next = p.pos + r;
            if (next > board.target()) {                     // exact-landing rule
                std::cout << p.name << " rolls " << r << " from " << p.pos
                          << " -> overshoots " << board.target() << ", stays\n";
            } else {
                std::cout << p.name << " rolls " << r << ": " << p.pos << " -> " << next << "\n";
                p.pos = board.resolve(next);                 // snakes/ladders apply here
                if (p.pos == board.target()) {
                    std::cout << "*** " << p.name << " reached " << board.target() << " and wins! ***\n";
                    return;
                }
            }
            turn = (turn + 1) % players.size();               // next player
        }
    }
};

int main() {
    Board board(30);            // small board to finish fast
    board.addLadder(3, 11);
    board.addLadder(6, 17);
    board.addSnake(19, 5);
    board.addSnake(27, 1);

    // Scripted rolls (alice and bob alternate)
    ScriptedDice dice({
        3,   // alice 0->3 ladder ->11
        6,   // bob   0->6 ladder ->17
        6,   // alice 11->17
        2,   // bob   17->19 snake ->5
        5,   // alice 17->22
        4,   // bob   5->9
        6,   // alice 22->28
        3,   // bob   9->12
        2,   // alice 28->30 WIN
    });

    Game game(board, dice, {"Alice", "Bob"});
    game.play();
}
```

**Output:**

```
Alice rolls 3: 0 -> 3
      ladder up 3 -> 11
Bob rolls 6: 0 -> 6
      ladder up 6 -> 17
Alice rolls 6: 11 -> 17
Bob rolls 2: 17 -> 19
      snake down 19 -> 5
Alice rolls 5: 17 -> 22
Bob rolls 4: 5 -> 9
Alice rolls 6: 22 -> 28
Bob rolls 3: 9 -> 12
Alice rolls 2: 28 -> 30
*** Alice reached 30 and wins! ***
```

### Dry run — follow the pieces

1. **Alice** rolls 3: `0→3`, lands on a ladder foot → climbs to **11**.
2. **Bob** rolls 6: `0→6`, ladder → **17**.
3. **Alice** rolls 6: `11→17` (no jump there) → 17.
4. **Bob** rolls 2: `17→19`, lands on a snake head → slides to **5**. (The snake erased Bob's earlier ladder gain — that's the game's drama.)
5. **Alice** 5: `17→22`. **Bob** 4: `5→9`.
6. **Alice** 6: `22→28`. **Bob** 3: `9→12`.
7. **Alice** rolls 2: `28→30` — lands *exactly* on the target → **wins**. (Had she rolled 3, `28+3=31 > 30` → overshoot, stay put.)

Notice every jump came from the **data map**, never an `if`. Adding a snake is one `addSnake(...)` call, not a code change — that's the data-driven win.

### Scaling notes & variations

- **Random play.** Swap `ScriptedDice` for a `RandomDice` using `<random>`. The game code is untouched — that's why the dice is an interface.
- **Roll-a-6-rolls-again.** A common variant: a 6 grants an extra turn. Add it in the loop without touching the board.
- **Multiple dice / bigger boards.** Parametrise `Dice` and board size; nothing else changes.
- **Shortest-game analysis.** Treat the board as a graph (each cell → cells reachable by 1–6, then jumps) and BFS for the minimum number of rolls to reach N — a nice follow-up question.
- **Observers.** A `GameObserver` can animate the board or log a replay without the game knowing about the UI.

---

# How this satisfies SOLID

- **S — Single Responsibility.** `Board` owns geometry/jumps, `Dice` produces rolls, `Game` runs the loop, `Player` holds position.
- **O — Open/Closed.** Add `RandomDice`, a 6-rolls-again rule, or more snakes without editing existing classes.
- **L — Liskov.** Any `Dice` substitutes for another; the game calls `roll()` uniformly.
- **I — Interface Segregation.** `Dice` is a single-method interface.
- **D — Dependency Inversion.** `Game` depends on the `Dice` abstraction, not on a concrete random generator — which is exactly what makes it testable.

---

# Interview Q&A bank

**Q1. How do you model snakes and ladders without `if` chains?**
As a data map `start → destination`. A jump is a ladder if dest > start, a snake if dest < start. `resolve(pos)` looks it up.

**Q2. Why hide the dice behind an interface?**
So tests use a deterministic `ScriptedDice` (reproducible output) while production uses `RandomDice`. Dependency Inversion enables testability.

**Q3. What's the exact-landing rule and why does it matter?**
If `pos + roll > N`, you don't move. Forgetting it lets players win by overshooting.

**Q4. How do you find the minimum rolls to finish?**
Model cells as a graph (each cell connects to the 6 reachable cells after applying jumps) and BFS from cell 0 to N.

**Q5. How would you add 'roll a 6 → roll again'?**
In the turn loop, if `roll == 6`, don't advance `turn`. No board change needed.

**Q6. Can a ladder land on a snake head (or chain)?**
By rule, no chaining — `resolve` applies a single jump. If your board allows it, loop `resolve` until stable (and guard against cycles).

**Q7. Where does turn order live?**
In `Game` as a `turn` index advanced with modulo — the same pattern as Tic-Tac-Toe.

---

# Pitfalls & curveballs

- **`if`-chains for jumps.** Use a map; snakes and ladders are the same operation.
- **Skipping the exact-landing rule.** Overshooting must keep the player in place.
- **Random dice in tests.** Non-deterministic output is untestable — inject a scripted dice.
- **Resolving the jump before moving.** Advance to the landing cell *first*, then resolve.
- **Infinite jump chains.** If you allow chaining, detect cycles or the game can loop forever.

---

# Exercises

**Beginner**
1. Add a `RandomDice` using `<random>` and play a real game.
2. Add a third player and confirm the turn rotation.

**Intermediate**
3. Implement the "roll a 6 → extra turn" variant.
4. Add a `GameObserver` that prints a one-line scoreboard after each turn.

**Advanced**
5. Compute the **minimum number of rolls** to finish via BFS on the board graph.
6. Support jump **chaining** (ladder onto a snake) safely, detecting cycles.

---

# 📚 References / further reading
- *Design Patterns* (GoF) — Strategy (dice), State (turns), Observer.
- LeetCode 909 (Snakes and Ladders) — the BFS shortest-game variant.
- *The Art of Computer Programming* (Knuth) — random number generation for fair dice.

---

# ✅ Takeaways
- **Model snakes and ladders as a data map**, not `if` chains — both are just "this cell sends you elsewhere".
- **Inject the dice** behind an interface so the game is deterministic and testable.
- Enforce the **exact-landing** rule (overshoot ⇒ stay).
- The same **board + dice + turn-loop** skeleton scales to Ludo, Monopoly, and BFS shortest-game analysis.

➡ Next: [ATM](./20_ATM.md)
