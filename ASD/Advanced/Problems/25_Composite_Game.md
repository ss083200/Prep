# Problem 25: Composite Game (Multi-Game Grundy XOR)

## Problem Statement
Given K independent games played simultaneously, a player must make a move in **exactly one** game on their turn. A player loses when they cannot make any move (all games are in terminal states). Given the Grundy number of each individual game, determine the winner.

**Example:** 3 Nim piles + 2 DAG token games, all played at once.

---

## The Sprague-Grundy Theorem

```
╔══════════════════════════════════════════════════════════════════╗
║  FUNDAMENTAL THEOREM OF COMBINATORIAL GAME THEORY:              ║
║                                                                  ║
║  For K independent games with Grundy values g₁, g₂, ..., gₖ: ║
║                                                                  ║
║  Combined Grundy value = g₁ ⊕ g₂ ⊕ ... ⊕ gₖ                 ║
║                                                                  ║
║  If XOR ≠ 0 → First player WINS                                ║
║  If XOR = 0 → Second player WINS                               ║
║                                                                  ║
║  This works because:                                             ║
║  • Each game is independent (move in one doesn't affect others)║
║  • Terminal = all games at Grundy 0 → XOR = 0                  ║
║  • XOR satisfies the same winning/losing structure as Nim      ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Why XOR? Deep Intuition

```
Think of Grundy numbers as "pile sizes in an equivalent Nim game."

Sprague-Grundy says: EVERY impartial game position with Grundy value g
is equivalent to a Nim pile of size g.

So K independent games are just like K Nim piles!

Game 1 (token on DAG): g₁ = 3  ←→  Nim pile of 3
Game 2 (subtraction game): g₂ = 5  ←→  Nim pile of 5  
Game 3 (Nim pile): g₃ = 2  ←→  Nim pile of 2

Combined: 3 ⊕ 5 ⊕ 2 = 011 ⊕ 101 ⊕ 010 = 100 = 4 ≠ 0
→ First player wins!
```

---

## Complete Example

```
GAME SETUP:
═══════════════════════════════════════════

Game A: Nim pile with 4 stones (remove 1-4)
  → Grundy = 4

Game B: DAG game, token at node with g=3
  DAG:     start(g=3) → (g=2)
              ↓           ↓
            (g=0)       (g=1) → (g=0)
  → Grundy = 3

Game C: Subtraction game {1,2,3}, pile size 7
  g(7) = 7 % 4 = 3
  → Grundy = 3

COMBINED: 4 ⊕ 3 ⊕ 3 = 100 ⊕ 011 ⊕ 011 = 100 = 4 ≠ 0
→ First player WINS!

WINNING STRATEGY:
  Need to make XOR = 0.
  Current XOR = 4.
  
  Option 1: Change Game A's Grundy to g₁' where g₁' ⊕ 3 ⊕ 3 = 0
    g₁' = 3 ⊕ 3 = 0. Can we move Game A to Grundy 0?
    Yes! Remove all 4 stones from Nim pile. ✓
    
  Option 2: Change Game B's Grundy to g₂' where 4 ⊕ g₂' ⊕ 3 = 0
    g₂' = 4 ⊕ 3 = 7. Need to reach a node with g=7 from g=3.
    Grundy values only decrease along paths usually... ✗ (can't)
    
  Choose Option 1: Remove 4 stones from pile A.
  New state: (0, 3, 3), XOR = 0 → opponent faces losing position!
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

// Compute Grundy for a subtraction game
vector<int> computeSubtractionGrundy(int maxVal, const vector<int>& moves) {
    vector<int> g(maxVal + 1, 0);
    vector<bool> seen(maxVal + 1, false);
    
    for (int x = 1; x <= maxVal; x++) {
        for (int m : moves)
            if (x - m >= 0)
                seen[g[x - m]] = true;
        
        int mex = 0;
        while (seen[mex]) mex++;
        g[x] = mex;
        
        for (int m : moves)
            if (x - m >= 0)
                seen[g[x - m]] = false;
    }
    return g;
}

// Compute Grundy for a DAG game
vector<int> computeDAGGrundy(int n, const vector<vector<int>>& adj) {
    vector<int> grundy(n, 0);
    vector<bool> visited(n, false);
    vector<int> topo;
    
    function<void(int)> dfs = [&](int u) {
        visited[u] = true;
        for (int v : adj[u])
            if (!visited[v]) dfs(v);
        topo.push_back(u);
    };
    
    for (int i = 0; i < n; i++)
        if (!visited[i]) dfs(i);
    
    vector<bool> seen(n + 1, false);
    for (int u : topo) {
        for (int v : adj[u])
            seen[grundy[v]] = true;
        
        int mex = 0;
        while (seen[mex]) mex++;
        grundy[u] = mex;
        
        for (int v : adj[u])
            seen[grundy[v]] = false;
    }
    return grundy;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int K;  // number of independent games
    cin >> K;
    
    int totalXOR = 0;
    
    for (int game = 0; game < K; game++) {
        string type;
        cin >> type;
        
        if (type == "nim") {
            int pile;
            cin >> pile;
            totalXOR ^= pile;  // Grundy of standard Nim pile = pile size
            
        } else if (type == "subtraction") {
            int pile, numMoves;
            cin >> pile >> numMoves;
            vector<int> moves(numMoves);
            for (int& m : moves) cin >> m;
            
            auto g = computeSubtractionGrundy(pile, moves);
            totalXOR ^= g[pile];
            
        } else if (type == "dag") {
            int n, m, start;
            cin >> n >> m >> start;
            vector<vector<int>> adj(n);
            for (int i = 0; i < m; i++) {
                int u, v;
                cin >> u >> v;
                adj[u].push_back(v);
            }
            auto g = computeDAGGrundy(n, adj);
            totalXOR ^= g[start];
        }
    }
    
    if (totalXOR != 0)
        cout << "First player wins (XOR = " << totalXOR << ")\n";
    else
        cout << "Second player wins\n";
    
    return 0;
}
```

---

## Finding the Winning Move

```cpp
// After computing individual Grundy values g[0..K-1]:
void findWinningMove(vector<int>& g) {
    int xorAll = 0;
    for (int x : g) xorAll ^= x;
    
    if (xorAll == 0) {
        cout << "No winning move (losing position)\n";
        return;
    }
    
    // Find a game i where we can reduce g[i] to g[i] ^ xorAll < g[i]
    for (int i = 0; i < g.size(); i++) {
        int target = g[i] ^ xorAll;
        if (target < g[i]) {
            cout << "Win by changing game " << i 
                 << " from Grundy " << g[i] 
                 << " to Grundy " << target << "\n";
            // The actual move: find a state in game i with Grundy = target
            return;
        }
    }
}
```

---

## Summary Table of Game Types

```
┌─────────────────────┬──────────────────────┬───────────────────┐
│ Game Type           │ Single Grundy        │ Combination       │
├─────────────────────┼──────────────────────┼───────────────────┤
│ Standard Nim        │ g = pile_size        │ XOR all piles     │
│ Subtraction {S}     │ g = computed via mex │ XOR all Grundys   │
│ Token on DAG        │ g = mex(successors)  │ XOR all tokens    │
│ Turning Turtles     │ g = position-based   │ XOR all Grundys   │
│ Wythoff (2D Nim)    │ Special formula      │ Cannot XOR simply │
└─────────────────────┴──────────────────────┴───────────────────┘

WARNING: XOR only works for INDEPENDENT games!
If games interact (one move affects multiple games), S-G doesn't apply directly.
```

---

## Common Pitfalls

1. **Games must be independent** — if moving in one game changes another game's state, you can't just XOR
2. **Must be impartial** — both players have the same moves available (no chess-like games)
3. **Normal play** — last player to move wins. For **misère** play (last mover loses), modify: if all Grundy ≤ 1, XOR result is flipped
4. **Grundy = 0 means LOSE for the player to move**, not "game is over"

---

## Complexity
| Operation | Time |
|-----------|------|
| Compute K individual Grundy values | O(Σ game_i complexity) |
| XOR combination | O(K) |
| Find winning move | O(K) |

---

## Key Takeaways
- The Sprague-Grundy theorem is the **unifying framework** for all impartial games
- Every impartial game position is equivalent to a Nim pile of some size (its Grundy number)
- Independent games combine via XOR — this is the whole power of the theorem
- To solve any composite game: (1) compute Grundy for each component, (2) XOR all, (3) non-zero = first wins
- This extends Nim to arbitrary game structures: DAGs, subtraction games, Wythoff variants, etc.

## Related
- [Game Theory & Grundy Concept](../Concepts/Game_Theory_Grundy.md)
- [Problem 23: Stone Game (Nim)](23_Stone_Game_Nim.md)
- [Problem 24: Game on Graph (DAG)](24_Game_On_Graph.md)
