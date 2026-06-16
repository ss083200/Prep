# Game Theory & Nim — Combinatorial Game Theory for CP

> **Goal:** Master the game theory concepts that appear in competitive programming — Nim, Sprague-Grundy theorem, and combinatorial games. Many "who wins?" problems reduce to XOR of Grundy values.

---

## 0. What Is This & Why Should You Care?

**What is Combinatorial Game Theory?**

Combinatorial game theory studies two-player games where both players have perfect information, there's no randomness, and one player eventually cannot move (and loses). It answers the fundamental question: **"Given an initial game state, if both players play optimally, who wins — the first player or the second?"**

The beautiful insight is that for a huge class of games, the answer reduces to a SINGLE number (the Grundy value) and a SINGLE operation (XOR). You don't need to simulate the game — you just compute this number.

**Why does this matter for CP/DSA?**

1. **"Who wins?" problems appear regularly in contests.** Codeforces, ICPC, and interview problems frequently present a game and ask who wins with optimal play. Without game theory, you'd need to simulate all possible game states (exponential). With it, you compute a value in O(n) or less.

2. **The Sprague-Grundy theorem is a universal tool.** ANY impartial game (both players have the same moves) can be analyzed using Grundy numbers. Once you compute the Grundy value, the answer is immediate: non-zero = first player wins, zero = second player wins.

3. **Multiple independent games combine trivially.** If you have 5 separate sub-games happening simultaneously, you just XOR their Grundy values. This is incredibly powerful.

4. **Pattern recognition:** Many game problems have Grundy values that follow simple periodic patterns. Compute a few values, spot the pattern, done.

**When will you use this?**

- **"Two players take turns removing stones. Who wins?"** → Nim / Sprague-Grundy
- **"Players alternate moves on a graph/grid. Who wins?"** → Grundy on DAG (compute from terminal states backward)
- **"Multiple independent games played simultaneously"** → XOR of all Grundy values
- **"First player wins or second player wins?"** with optimal play → Game theory
- **"Game with restricted moves (can only take 1, 3, or 4 stones)"** → Compute Grundy values, find period
- **"Nim variant (misère, Wythoff, staircase)"** → Known theorems and formulas

**Key insight to remember:** If the problem involves two players alternating turns with no randomness, and asks "who wins?", your first thought should be: "Can I model this as an impartial game and compute Grundy values?" If yes, the answer is XOR of all sub-game Grundy values compared to 0.

---

## 1. Combinatorial Game Theory — Setup

```
┌───────────────────────────────────────────────────────────────┐
│ IMPARTIAL GAME DEFINITION:                                     │
│                                                                │
│ • Two players alternate turns                                 │
│ • Both players have the SAME available moves (impartial)      │
│ • Game state fully determines available moves                 │
│ • No randomness, no hidden information                        │
│ • The player who CANNOT move loses (normal play convention)  │
│                                                                │
│ Examples: Nim, many "remove stones" problems                  │
│ NON-examples: Chess (different moves per player = partisan)  │
└───────────────────────────────────────────────────────────────┘
```

---

## 2. Nim — The Foundational Game

```
Rules:
  • n piles of stones, pile i has aᵢ stones
  • Each turn: choose a pile, remove any positive number of stones from it
  • The player who takes the LAST stone wins

Example: Piles = [3, 4, 5]
```

### Nim-Sum (XOR) Theorem

```
┌───────────────────────────────────────────────────────────────┐
│ BOUTON'S THEOREM (1901):                                       │
│                                                                │
│   First player WINS if and only if:                           │
│     a₁ ⊕ a₂ ⊕ ... ⊕ aₙ ≠ 0                                │
│                                                                │
│   (where ⊕ is XOR)                                           │
│                                                                │
│   If XOR = 0: LOSING position (current player loses)         │
│   If XOR ≠ 0: WINNING position (current player wins)         │
└───────────────────────────────────────────────────────────────┘

Example: [3, 4, 5]
  3 ⊕ 4 ⊕ 5 = 011 ⊕ 100 ⊕ 101 = 010 = 2 ≠ 0
  → First player WINS!

Strategy: Make a move that results in XOR = 0 for your opponent.
  Find pile where you can reduce it to make XOR = 0.
  
  Target XOR = 0: need piles to XOR to 0
  Current XOR = 2 = 010₂
  Pick pile 5 (101₂): 5 ⊕ 2 = 7? No...
  
  Rule: For pile aᵢ, if aᵢ ⊕ (total XOR) < aᵢ, reduce pile to aᵢ ⊕ (total XOR)
  Pile 3: 3 ⊕ 2 = 1 < 3 → reduce pile 3 from 3 to 1
  New state: [1, 4, 5] → 1 ⊕ 4 ⊕ 5 = 0 → opponent in losing position ✓
```

### Why XOR Works — Proof Sketch

```
Three conditions for a "losing position" characterization:
  1. Terminal position (no moves) has XOR = 0 (empty piles) ✓
  2. From XOR ≠ 0: there exists a move to XOR = 0 ✓
     (reduce some pile to flip the leading 1-bit of XOR)
  3. From XOR = 0: every move leads to XOR ≠ 0 ✓
     (changing one pile changes at least one bit of XOR)
```

---

## 3. Sprague-Grundy Theorem

> Generalizes Nim to ALL impartial games. Every game position has a "Grundy number" (nimber), and the game behaves as if it's a pile of that size in Nim.

```
GRUNDY NUMBER (SG value / nimber):

  G(terminal position) = 0   (losing position = no moves)
  G(position) = mex({G(next₁), G(next₂), ...})
  
  where mex (minimum excludant) = smallest non-negative integer 
  NOT in the set.

  mex({0, 1, 2}) = 3
  mex({0, 2, 3}) = 1
  mex({1, 2}) = 0
  mex({}) = 0

┌───────────────────────────────────────────────────────────────┐
│ KEY RESULT:                                                    │
│   • Position is LOSING (P-position) ⟺ G(position) = 0       │
│   • Position is WINNING (N-position) ⟺ G(position) > 0      │
│                                                                │
│ For INDEPENDENT sub-games played simultaneously:              │
│   G(game) = G(subgame₁) ⊕ G(subgame₂) ⊕ ... ⊕ G(subgameₙ) │
│   (XOR of Grundy values — just like Nim!)                    │
└───────────────────────────────────────────────────────────────┘
```

### Computing Grundy Values

```cpp
// Compute Grundy numbers for a subtraction game
// Can remove 1, 2, or 3 stones from a pile
vector<int> computeGrundy(int maxN) {
    vector<int> grundy(maxN + 1, 0);
    for (int n = 1; n <= maxN; n++) {
        set<int> reachable;
        // All positions reachable in one move
        for (int move = 1; move <= 3 && move <= n; move++)
            reachable.insert(grundy[n - move]);
        // mex: smallest non-negative integer not in the set
        int mex = 0;
        while (reachable.count(mex)) mex++;
        grundy[n] = mex;
    }
    return grundy;
}
```

### Example: Subtraction Game S = {1, 2, 3}

```
n:       0  1  2  3  4  5  6  7  8  9  10  11  12 ...
G(n):    0  1  2  3  0  1  2  3  0  1   2   3   0 ...

Pattern: G(n) = n mod 4  (period = max(S) + 1 = 4)

With piles [5, 7, 3]:
  G(5) ⊕ G(7) ⊕ G(3) = 1 ⊕ 3 ⊕ 3 = 1 ≠ 0
  → First player WINS
```

---

## 4. Common Game Types & Their Grundy Values

### Standard Nim: remove any amount from one pile
```
G(pile of size n) = n
Overall: G = a₁ ⊕ a₂ ⊕ ... ⊕ aₙ
```

### Nim with restricted moves S = {s₁, s₂, ..., sₖ}
```
Can only remove sᵢ stones at a time.
Compute Grundy values — they're always periodic!
Period divides LCM of (s₁+1, s₂+1, ...) or similar.
```

### Wythoff's Game
```
Two piles. Can remove any amount from ONE pile, OR remove the SAME
amount from BOTH piles.

Losing positions (cold positions):
  (0,0), (1,2), (3,5), (4,7), (6,10), (8,13), ...
  
  aₖ = ⌊k × φ⌋,  bₖ = aₖ + k
  where φ = (1+√5)/2 ≈ 1.618 (golden ratio!)
```

### Staircase Nim
```
Stones on a staircase (positions 0, 1, 2, ..., n).
Move: take any stones from position i > 0 and put on position i-1.
      Stones on position 0 are "dead."

Solution: Only consider ODD-indexed positions!
  G = a₁ ⊕ a₃ ⊕ a₅ ⊕ ...
```

---

## 5. Game on Graphs

```
Token on a vertex of a DAG. Players alternate moving the token along
an edge. Player who can't move loses.

G(terminal/sink vertex) = 0
G(v) = mex({G(u) : edge v→u exists})

Process in reverse topological order.
```

```cpp
// Grundy values for a game on a DAG
vector<int> grundyDAG(vector<vector<int>>& adj, int n) {
    // Assume adj is in topological order (or compute topo sort first)
    vector<int> grundy(n, 0);
    vector<int> topo = topoSort(adj, n);
    
    for (int i = topo.size() - 1; i >= 0; i--) {
        int v = topo[i];
        set<int> reachable;
        for (int u : adj[v])
            reachable.insert(grundy[u]);
        int mex = 0;
        while (reachable.count(mex)) mex++;
        grundy[v] = mex;
    }
    return grundy;
}
```

---

## 6. Multi-Game Compositions

```
When a position consists of INDEPENDENT sub-games:
  Overall Grundy = G₁ ⊕ G₂ ⊕ ... ⊕ Gₖ

Example: Multiple separate Nim piles → XOR all pile sizes
Example: Multiple tokens on a DAG (one move per turn on any token)
         → XOR all individual Grundy values

The player wins iff overall Grundy ≠ 0.
Winning strategy: make a move in some sub-game to bring XOR to 0.
```

---

## 7. Misère Nim (Last move loses)

```
If the LAST player to move LOSES (misère convention):

  Same analysis as normal Nim EXCEPT:
  • If all piles have size ≤ 1:
      Win if XOR = 0 (even number of piles with 1 stone)
  • If any pile has size > 1:
      Win if XOR ≠ 0 (SAME as normal Nim!)
      Strategy: play normal Nim until all piles ≤ 1, then adjust

┌─────────────────────────────────────────────────────────────┐
│ MISÈRE NIM: First player wins ⟺                           │
│   (XOR ≠ 0 AND some pile > 1)  OR  (XOR = 0 AND all ≤ 1) │
└─────────────────────────────────────────────────────────────┘
```

---

## 8. Divisor Game / Factorial Game

```
Divisor Game: Number n on board. A player picks divisor d (1 ≤ d < n)
and replaces n with n-d. Can't move when n=1.

G(1) = 0 (lose)
G(2) = 1 (move to 1)
G(3) = 1 (move to 2)
G(4) = 2 (move to 2 or 3)

Simple result: First player wins ⟺ n is EVEN!
  (If n is even, take d=1 to make it odd for opponent.
   Odd numbers have only odd divisors, so opponent makes it even for us.)
```

---

## 9. Template for CP Game Theory Problems

```cpp
// Step 1: Identify if the game is impartial
// Step 2: Identify independent sub-games
// Step 3: Compute Grundy value for each sub-game
// Step 4: XOR all Grundy values
// Step 5: XOR ≠ 0 → first player wins

int solve(vector<int>& piles) {
    int xorSum = 0;
    for (int pile : piles) {
        xorSum ^= grundy[pile];  // precomputed or formula-based
    }
    return xorSum != 0;  // 1 = first player wins, 0 = second wins
}
```

---

## 10. Quick Decision Table

| Game Type | First Player Wins When |
|---|---|
| Nim (piles a₁...aₙ) | a₁ ⊕ a₂ ⊕ ... ⊕ aₙ ≠ 0 |
| Single pile, remove {1..k} | n mod (k+1) ≠ 0 |
| Divisor game on n | n is even |
| Wythoff's game (a, b) | (a,b) is NOT a cold position |
| Staircase Nim | XOR of odd-indexed piles ≠ 0 |
| Game on DAG | Grundy(start) ≠ 0 |
| Multiple independent games | XOR of all Grundy values ≠ 0 |
| Misère Nim | See Section 7 |

---

## Related Topics

- [Binary Exponentiation](./Binary_Exponentiation.md) — binary representations in Nim analysis
- [Number Theory](./Number_Theory.md) — divisor games
- [Combinatorics](./Combinatorics.md) — counting positions
