# Game Theory & Sprague-Grundy Theorem

> **When to use:** Determine the winner of combinatorial games (two players, perfect information, no randomness, last-move-wins). Key tool: assign a "Grundy number" (nim-value) to each game state. Composite games are solved by XOR of individual Grundy numbers.

---

## 1. The Setup: Combinatorial Games

```
╔══════════════════════════════════════════════════════════════════╗
║  GAME CHARACTERISTICS (for Sprague-Grundy to apply):           ║
║                                                                  ║
║  1. Two players alternate turns                                  ║
║  2. Both players have SAME available moves (impartial)          ║
║  3. Perfect information (no hidden state)                       ║
║  4. Game MUST end (no infinite play)                            ║
║  5. Last player to move WINS (normal play convention)           ║
║     (Player who can't move LOSES)                               ║
║                                                                  ║
║  Examples: Nim, removing stones, graph traversal games,         ║
║  subtraction games, Wythoff's game                              ║
║                                                                  ║
║  NON-examples: Chess (different moves for each player),         ║
║  card games (hidden info), games with draws                     ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. The Game of Nim — Foundation

**Nim:** There are several piles of stones. Each turn, a player removes any positive number of stones from ONE pile. The player who takes the last stone wins.

```
Example: Piles = [3, 5, 7]

Player 1's turn: can remove 1-3 from pile 1, 1-5 from pile 2, or 1-7 from pile 3.

KEY THEOREM (Bouton, 1901):
  First player WINS if and only if XOR of all pile sizes ≠ 0.
  
  [3, 5, 7]: 3 ⊕ 5 ⊕ 7 = 011 ⊕ 101 ⊕ 111 = 001 ≠ 0
  → First player wins!

  [3, 5, 6]: 3 ⊕ 5 ⊕ 6 = 011 ⊕ 101 ⊕ 110 = 000 = 0
  → Second player wins!
```

---

## 3. Why XOR? — Intuition

```
╔══════════════════════════════════════════════════════════════════╗
║  WHY XOR WORKS FOR NIM:                                        ║
║                                                                  ║
║  A position is LOSING (for the player to move) if XOR = 0.    ║
║  A position is WINNING if XOR ≠ 0.                            ║
║                                                                  ║
║  Proof sketch:                                                   ║
║  1. Terminal state (all zeros) has XOR = 0 → LOSING ✓         ║
║  2. From XOR ≠ 0: there EXISTS a move to make XOR = 0         ║
║     (reduce a pile so that XOR becomes 0)                      ║
║  3. From XOR = 0: EVERY move makes XOR ≠ 0                    ║
║     (any change to one pile breaks the XOR balance)            ║
║                                                                  ║
║  So the winning strategy: always leave XOR = 0 for opponent!   ║
║                                                                  ║
║  Win state (XOR≠0) → move → Lose state (XOR=0) → forced       ║
║       ↑                                    move → Win state     ║
║       └────────────────────────────────────────────┘            ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 4. Sprague-Grundy Theorem — Generalizing Nim

The Sprague-Grundy theorem says: **EVERY impartial game position is equivalent to a Nim pile of some size.** That size is called the **Grundy number** (or nim-value).

```
╔══════════════════════════════════════════════════════════════════╗
║  GRUNDY NUMBER (mex rule):                                      ║
║                                                                  ║
║  G(position) = mex({G(next₁), G(next₂), ..., G(nextₖ)})      ║
║                                                                  ║
║  where mex(S) = "minimum excludant" = smallest non-negative    ║
║  integer NOT in set S.                                          ║
║                                                                  ║
║  Examples:                                                       ║
║    mex({0, 1, 2}) = 3                                          ║
║    mex({0, 1, 3}) = 2                                          ║
║    mex({1, 2, 3}) = 0                                          ║
║    mex({}) = 0                                                  ║
║                                                                  ║
║  KEY FACTS:                                                      ║
║  • G(position) = 0  ↔  LOSING position (for player to move)   ║
║  • G(position) > 0  ↔  WINNING position                       ║
║  • Position with G=k behaves exactly like a Nim pile of size k ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 5. Computing Grundy Numbers — Subtraction Game

**Game:** A pile of N stones. Each turn, remove 1, 2, or 3 stones. Last to move wins.

```
G(0) = mex({}) = 0                    ← can't move, LOSE
G(1) = mex({G(0)}) = mex({0}) = 1     ← remove 1 → state 0
G(2) = mex({G(1),G(0)}) = mex({1,0}) = 2
G(3) = mex({G(2),G(1),G(0)}) = mex({2,1,0}) = 3
G(4) = mex({G(3),G(2),G(1)}) = mex({3,2,1}) = 0  ← LOSE!
G(5) = mex({G(4),G(3),G(2)}) = mex({0,3,2}) = 1
G(6) = mex({G(5),G(4),G(3)}) = mex({1,0,3}) = 2
G(7) = mex({G(6),G(5),G(4)}) = mex({2,1,0}) = 3
G(8) = mex({G(7),G(6),G(5)}) = mex({3,2,1}) = 0  ← LOSE!

Pattern: G(n) = n % 4

  n:  0  1  2  3  4  5  6  7  8  9  10 11 12
G(n): 0  1  2  3  0  1  2  3  0  1  2  3  0
      L  W  W  W  L  W  W  W  L  W  W  W  L

Losing positions: multiples of 4 (when it's your turn, you lose)
```

---

## 6. Composite Games (Sprague-Grundy Theorem)

**The Power:** When a game consists of INDEPENDENT sub-games played simultaneously (move in exactly one sub-game per turn), the Grundy number of the composite game is the XOR of individual Grundy numbers!

```
╔══════════════════════════════════════════════════════════════════╗
║  COMPOSITE GAME THEOREM:                                        ║
║                                                                  ║
║  Game = Game₁ + Game₂ + ... + Gameₖ  (independent sub-games)  ║
║  Each turn: choose ONE sub-game and make a move in it.         ║
║  Lose when: no moves remain in ANY sub-game.                   ║
║                                                                  ║
║  G(Game) = G(Game₁) ⊕ G(Game₂) ⊕ ... ⊕ G(Gameₖ)            ║
║                                                                  ║
║  Position is LOSING iff G(Game) = 0                             ║
║  Position is WINNING iff G(Game) ≠ 0                           ║
║                                                                  ║
║  This is EXACTLY Nim! Each sub-game is like a "pile" of size   ║
║  equal to its Grundy number.                                    ║
╚══════════════════════════════════════════════════════════════════╝
```

### Example: Multiple Subtraction Games

```
3 piles, each with "remove 1, 2, or 3" rule:
Pile sizes: [5, 9, 13]

G(5) = 5 % 4 = 1
G(9) = 9 % 4 = 1  
G(13) = 13 % 4 = 1

Total: G = 1 ⊕ 1 ⊕ 1 = 1 ≠ 0 → First player WINS
```

---

## 7. Implementation — General Grundy Computation

```cpp
#include <bits/stdc++.h>
using namespace std;

// Compute Grundy number for a game state
// moves(state) returns set of states reachable in one move

// Method 1: Memoized recursion (for games with clear state space)
unordered_map<int, int> memo;

int grundy(int state) {
    if (memo.count(state)) return memo[state];
    
    set<int> reachable;
    for (int next : getMoves(state)) {
        reachable.insert(grundy(next));
    }
    
    // Compute mex
    int mex = 0;
    while (reachable.count(mex)) mex++;
    
    return memo[state] = mex;
}

// Method 2: Bottom-up for "pile games" with state = pile size
vector<int> computeGrundy(int maxN, vector<int>& moves) {
    // moves = set of allowed move sizes (e.g., {1, 2, 3})
    vector<int> g(maxN + 1, 0);
    
    for (int n = 1; n <= maxN; n++) {
        set<int> reachable;
        for (int m : moves) {
            if (n >= m) {
                reachable.insert(g[n - m]);
            }
        }
        int mex = 0;
        while (reachable.count(mex)) mex++;
        g[n] = mex;
    }
    
    return g;
}

// Solve composite game
bool firstPlayerWins(vector<int>& piles, vector<int>& grundyValues) {
    int xorSum = 0;
    for (int pile : piles) {
        xorSum ^= grundyValues[pile];
    }
    return xorSum != 0;
}
```

---

## 8. Game on a Graph

**Game:** A token starts at node S in a DAG. Players alternate moving the token along an edge. Player who can't move loses.

```
     1 → 2 → 4
     ↓       ↑
     3 ──────┘

G(4) = mex({}) = 0        ← no outgoing edges, LOSE
G(2) = mex({G(4)}) = mex({0}) = 1
G(3) = mex({G(4)}) = mex({0}) = 1
G(1) = mex({G(2), G(3)}) = mex({1, 1}) = mex({1}) = 0  ← LOSE!

If token starts at 1: second player wins.
If token starts at 2: first player wins.
```

```cpp
// Grundy numbers on a DAG (topological order)
vector<int> grundyDAG(vector<vector<int>>& adj, int n) {
    // Compute in-degrees, topological sort in reverse
    vector<int> g(n, 0);
    vector<int> topo; // reverse topological order (sinks first)
    
    // ... perform topological sort ...
    // Process nodes from sinks to sources
    
    for (int u : topo) {  // sinks first
        set<int> reachable;
        for (int v : adj[u]) {
            reachable.insert(g[v]);
        }
        int mex = 0;
        while (reachable.count(mex)) mex++;
        g[u] = mex;
    }
    
    return g;
}
```

---

## 9. Common Game Patterns & Their Grundy Numbers

```
╔══════════════════════════════════════════════════════════════════╗
║  PATTERN 1: Subtraction Game S = {s₁, s₂, ..., sₖ}           ║
║  Remove sᵢ stones from pile. G(n) is periodic with period      ║
║  = LCM or related to max(S)+1.                                 ║
║                                                                  ║
║  S = {1,2,3}: G(n) = n % 4                                    ║
║  S = {1,3,4}: G = 0,1,1,2,0,3,1,1,0,3,1,1,2... (period 12?) ║
║  → Always compute + look for period!                            ║
║                                                                  ║
║  PATTERN 2: Nim variants                                        ║
║  Standard Nim: G(pile) = pile size                              ║
║  Nim with max-k: G(n) = n % (k+1)                             ║
║  Staircase Nim: XOR of odd-indexed piles only                  ║
║                                                                  ║
║  PATTERN 3: Green Hackenbush on trees                           ║
║  G(tree rooted at ground) = XOR of (edge_count on each path)  ║
║                                                                  ║
║  PATTERN 4: Wythoff's Game                                      ║
║  Remove from one pile, or equal from both. Losing positions:   ║
║  (⌊nφ⌋, ⌊nφ²⌋) where φ = (1+√5)/2                          ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 10. Detailed Example: Multi-Pile Subtraction Game

```
Game: 3 piles of stones [7, 4, 11]
Rule: remove 1, 3, or 4 stones from any ONE pile per turn.
Who wins?

Step 1: Compute Grundy values for S = {1, 3, 4}

n:  0  1  2  3  4  5  6  7  8  9  10  11  12  13  14
G:  0  1  0  2  3  1  0  2  3  1   0   2   3   1   0

Derivation:
G(0) = mex({}) = 0
G(1) = mex({G(0)}) = mex({0}) = 1
G(2) = mex({G(1)}) = mex({1}) = 0    (can only remove 1)
G(3) = mex({G(2), G(0)}) = mex({0, 0}) = mex({0}) = 1? 
  Wait: from 3, remove 1→2, remove 3→0, remove 4→invalid
  G(3) = mex({G(2), G(0)}) = mex({0, 0}) = mex({0}) = 1
  Hmm, let me redo: G(2)=0, G(0)=0, so reachable = {0}
  G(3) = mex({0}) = 1? No wait...

Let me be more careful:
G(0) = mex({}) = 0
G(1) = mex({G(0)}) = mex({0}) = 1       (remove 1)
G(2) = mex({G(1)}) = mex({1}) = 0       (remove 1 only valid)
G(3) = mex({G(2), G(0)}) = mex({0, 0}) = mex({0}) = 1  (remove 1→2, remove 3→0)
G(4) = mex({G(3), G(1), G(0)}) = mex({1, 1, 0}) = mex({0,1}) = 2  (remove 1→3, 3→1, 4→0)
G(5) = mex({G(4), G(2), G(1)}) = mex({2, 0, 1}) = 3
G(6) = mex({G(5), G(3), G(2)}) = mex({3, 1, 0}) = 2
G(7) = mex({G(6), G(4), G(3)}) = mex({2, 2, 1}) = mex({1,2}) = 0

Step 2: Look up Grundy values for our piles
G(7) = 0, G(4) = 2, G(11) = ?

Continue computing...
G(7) = 0
G(8) = mex({G(7), G(5), G(4)}) = mex({0, 3, 2}) = 1
G(9) = mex({G(8), G(6), G(5)}) = mex({1, 2, 3}) = 0
G(10) = mex({G(9), G(7), G(6)}) = mex({0, 0, 2}) = mex({0,2}) = 1
G(11) = mex({G(10), G(8), G(7)}) = mex({1, 1, 0}) = mex({0,1}) = 2

Step 3: XOR all Grundy values
G(7) ⊕ G(4) ⊕ G(11) = 0 ⊕ 2 ⊕ 2 = 0

Answer: SECOND player wins! (XOR = 0 means current position is losing)
```

---

## 11. Finding Patterns in Grundy Numbers

In competitive programming, often compute Grundy for small values and find the pattern:

```cpp
// Strategy: compute G(0..100), print, look for period
void findPattern(vector<int>& moves, int maxN) {
    vector<int> g = computeGrundy(maxN, moves);
    
    // Print first values
    for (int i = 0; i <= min(maxN, 50); i++)
        cout << "G(" << i << ")=" << g[i] << " ";
    cout << endl;
    
    // Try to find period
    for (int period = 1; period <= maxN / 3; period++) {
        bool found = true;
        for (int i = period; i + period <= maxN; i++) {
            if (g[i] != g[i + period]) { found = false; break; }
        }
        if (found) {
            cout << "Period found: " << period << endl;
            break;
        }
    }
}
```

---

## 12. Nim Variants

### Staircase Nim
```
Piles: p₀, p₁, p₂, p₃, p₄, ...
Move: take any number from pᵢ (i>0) and move them to pᵢ₋₁.
(Stones in p₀ are "dead" — removed from play)

Solution: XOR of ODD-indexed piles only!
G = p₁ ⊕ p₃ ⊕ p₅ ⊕ ...

Why? Moves on even piles can be "countered" by opponent.
```

### Turning Turtles
```
N coins in a row. Turn over 1 or 2 CONSECUTIVE coins.
Rightmost turned coin must go from H→T.

G(position) = XOR of positions (0-indexed) of all Heads.
(Each Head acts as an independent Nim pile of size = its position)
```

---

## 13. Implementation — Complete Solution Template

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int T;
    cin >> T;
    
    while (T--) {
        int n;
        cin >> n;
        
        // Example: n piles, each pile is independent game
        int xorSum = 0;
        for (int i = 0; i < n; i++) {
            int pile;
            cin >> pile;
            
            // Compute Grundy for this pile (game-specific)
            // Example: standard Nim
            xorSum ^= pile;
            
            // Example: Nim with max 3
            // xorSum ^= (pile % 4);
            
            // Example: custom subtraction game — precompute G
            // xorSum ^= grundy[pile];
        }
        
        cout << (xorSum != 0 ? "First" : "Second") << "\n";
    }
    
    return 0;
}
```

---

## 14. Game Tree Visualization

```
     State: pile=3, moves={1,2}
     
              3 (G=0, LOSE)
            /   \
          2       1
        (G=1,W) (G=1,W)
        /  \      |
       1    0     0
     (G=1) (G=0) (G=0)
       |
       0
     (G=0)

G(0) = mex({}) = 0
G(1) = mex({G(0)}) = mex({0}) = 1
G(2) = mex({G(1), G(0)}) = mex({1, 0}) = 2?

Wait, for moves={1,2}:
G(0) = 0
G(1) = mex({G(0)}) = mex({0}) = 1
G(2) = mex({G(1), G(0)}) = mex({1, 0}) = 2
G(3) = mex({G(2), G(1)}) = mex({2, 1}) = 0  ← LOSE!

Pattern for S={1,2}: G(n) = n % 3
Losing positions: multiples of 3.
```

---

## 15. Common Mistakes

1. **Forgetting mex({}) = 0** — Terminal states (no moves) have Grundy number 0.

2. **Not recognizing composite games** — If sub-games are independent, XOR their Grundy numbers. If they're not independent (move in one affects another), you can't decompose.

3. **Misère convention** — Some problems use "last player to move LOSES." For Nim, the strategy changes slightly at the end. For general games, misère is much harder.

4. **Overflow in Grundy computation** — If state space is huge, compute small values and find the period/pattern.

5. **Assuming Grundy = pile size** — Only true for standard Nim. Other games need explicit computation.

---

## 16. Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  GAME THEORY PROBLEM? Ask:                                      ║
║                                                                  ║
║  1. Is it standard Nim? → XOR pile sizes                       ║
║  2. Is it Nim with "max k"? → G(n) = n%(k+1)                  ║
║  3. Is it subtraction game S? → Compute G, find period         ║
║  4. Multiple independent games? → XOR Grundy numbers           ║
║  5. Game on a DAG? → Compute G by reverse topological order    ║
║  6. Game on a tree? → Often Green Hackenbush or Colon Principle ║
║  7. Can't find pattern? → Compute G for small N, print, OEIS   ║
║                                                                  ║
║  COMMON TRAPS:                                                   ║
║  • "Who wins?" with large N → find the period!                 ║
║  • "First move to win?" → find k where G(state-k)=0          ║
║  • Misère Nim → normal strategy except if all piles=1         ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [CF 850C — Arpa and a game with Mojtaba](https://codeforces.com/contest/850/problem/C) — Game theory + Grundy
- [SPOJ MNIM — Nim (easy)](https://www.spoj.com/problems/MNIM/) — Standard Nim
- [CF 768E — Game of Stones](https://codeforces.com/problemset/problem/768/E) — Grundy with constraints
- [HackerRank — Game of Stones](https://www.hackerrank.com/challenges/game-of-stones-1) — Subtraction game
- [CF 1194D — 1-2-3](https://codeforces.com/contest/1194/problem/D) — Find Grundy pattern

## Related Files
- [Two SAT](Two_SAT.md) — Graph theory for constraint solving
- [Treap / RBST](Treap_RBST.md) — Data structure games sometimes appear
