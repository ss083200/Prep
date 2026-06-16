# Problem 24: Game on Graph (Grundy on DAG)

## Problem Statement
Given a directed acyclic graph (DAG) with N nodes, a token starts on node `s`. Two players alternate moving the token along a directed edge. The player who cannot move (stuck at a node with no outgoing edges) **loses**. Determine who wins with optimal play.

**Constraints:** N ≤ 10⁵, edges ≤ 2×10⁵

---

## Why Grundy on DAG?
Each node in the DAG represents a game state. Nodes with no outgoing edges are terminal (Grundy = 0 = losing for player to move). For other nodes, the Grundy number is computed by mex of reachable Grundy values. Process in **reverse topological order** (sinks first).

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  ALGORITHM:                                                      ║
║                                                                  ║
║  1. Topological sort the DAG                                    ║
║  2. Process nodes in REVERSE topological order (sinks first)   ║
║  3. For each node u:                                            ║
║       g[u] = mex({ g[v] : (u → v) is an edge })              ║
║  4. If g[start] ≠ 0 → First player wins                       ║
║     If g[start] = 0 → Second player wins                      ║
║                                                                  ║
║  If you only need WIN/LOSE (not Grundy numbers):               ║
║  - Node is LOSING if ALL successors are WINNING                ║
║  - Node is WINNING if ANY successor is LOSING                  ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
DAG:
     1 → 2 → 4
     ↓   ↓
     3 → 5
     ↓
     6

Edges: 1→2, 1→3, 2→4, 2→5, 3→5, 3→6

Reverse topological order: 4, 5, 6, 2, 3, 1

Step-by-step Grundy computation:
  Node 4: out-degree 0 → g[4] = 0 (terminal, LOSE)
  Node 5: out-degree 0 → g[5] = 0 (terminal, LOSE)
  Node 6: out-degree 0 → g[6] = 0 (terminal, LOSE)
  
  Node 2: neighbors = {4, 5}
    g[2] = mex({g[4], g[5]}) = mex({0, 0}) = 1 (WIN)
  
  Node 3: neighbors = {5, 6}
    g[3] = mex({g[5], g[6]}) = mex({0, 0}) = 1 (WIN)
  
  Node 1: neighbors = {2, 3}
    g[1] = mex({g[2], g[3]}) = mex({1, 1}) = 0 (LOSE)

Starting at node 1: g[1] = 0 → Second player wins!

Intuition: From node 1, all moves lead to nodes with g≠0 (winning for opponent).
  Move to 2 → opponent moves to 4 or 5 (both terminal) → you lose
  Move to 3 → opponent moves to 5 or 6 (both terminal) → you lose
```

---

## Another Example

```
DAG with more structure:
     1 → 2 → 3 → 7
     ↓       ↓
     4 → 5 → 6

Edges: 1→2, 1→4, 2→3, 3→7, 3→6, 4→5, 5→6

Reverse topo: 7, 6, 3, 5, 2, 4, 1

  g[7] = 0
  g[6] = 0
  g[3] = mex({g[7], g[6]}) = mex({0, 0}) = 1
  g[5] = mex({g[6]}) = mex({0}) = 1
  g[2] = mex({g[3]}) = mex({1}) = 0
  g[4] = mex({g[5]}) = mex({1}) = 0
  g[1] = mex({g[2], g[4]}) = mex({0, 0}) = 1

Starting at node 1: g[1] = 1 → First player wins!
Winning move: go to node 2 (or 4), giving opponent g=0 position.
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n, m, start;
    cin >> n >> m >> start;
    
    vector<vector<int>> adj(n + 1);
    vector<int> indeg(n + 1, 0);
    
    for (int i = 0; i < m; i++) {
        int u, v;
        cin >> u >> v;
        adj[u].push_back(v);
    }
    
    // Compute topological order using Kahn's
    // But we need reverse topo → compute topo, then reverse
    // Alternative: use DFS post-order
    
    vector<int> topo;
    vector<bool> visited(n + 1, false);
    
    function<void(int)> dfs = [&](int u) {
        visited[u] = true;
        for (int v : adj[u]) {
            if (!visited[v]) dfs(v);
        }
        topo.push_back(u);  // post-order = reverse topo
    };
    
    for (int i = 1; i <= n; i++)
        if (!visited[i]) dfs(i);
    
    // topo is in reverse topological order (sinks come first)
    // Process in this order
    
    vector<int> grundy(n + 1, 0);
    
    for (int u : topo) {
        if (adj[u].empty()) {
            grundy[u] = 0;  // terminal
        } else {
            set<int> reachable;
            for (int v : adj[u]) {
                reachable.insert(grundy[v]);
            }
            int mex = 0;
            while (reachable.count(mex)) mex++;
            grundy[u] = mex;
        }
    }
    
    if (grundy[start] != 0)
        cout << "First player wins\n";
    else
        cout << "Second player wins\n";
    
    // Print winning move if first player wins
    if (grundy[start] != 0) {
        for (int v : adj[start]) {
            if (grundy[v] == 0) {
                cout << "Winning move: go to node " << v << "\n";
                break;
            }
        }
    }
    
    return 0;
}
```

---

## Optimized mex with Boolean Array

For graphs with high out-degree, using `set` for mex is slow. Use a boolean array:

```cpp
vector<int> grundy(n + 1, 0);
vector<bool> seen(n + 1, false);  // reusable buffer

for (int u : topo) {
    // Mark reachable Grundy values
    for (int v : adj[u])
        seen[grundy[v]] = true;
    
    // Find mex
    int mex = 0;
    while (seen[mex]) mex++;
    grundy[u] = mex;
    
    // Clean up (only clear what we marked)
    for (int v : adj[u])
        seen[grundy[v]] = false;
}
```

---

## Win/Lose Only (No Grundy Numbers Needed)

If the game is single-player (no composite games), you only need win/lose:

```cpp
// 0 = LOSE (for player to move), 1 = WIN
vector<int> state(n + 1, 0);  // default LOSE (no moves)

for (int u : topo) {
    for (int v : adj[u]) {
        if (state[v] == 0) {  // found a successor that's LOSING
            state[u] = 1;     // so this position is WINNING
            break;
        }
    }
}
```

---

## Complexity
| Operation | Time |
|-----------|------|
| Topological sort | O(V + E) |
| Grundy computation | O(V + E) |
| **Total** | **O(V + E)** |

---

## When to Use Full Grundy vs Win/Lose
- **Win/Lose only:** single game, single token → just need state[start]
- **Full Grundy numbers:** multiple independent games combined → XOR individual Grundy values (next problem!)

---

## Key Takeaways
- DAG game positions map naturally to Grundy numbers
- Process in reverse topological order (sinks/terminals first)
- Terminal nodes = Grundy 0 = LOSE for player to move
- Winning strategy: always move to a successor with Grundy = 0
- DFS post-order gives reverse topological order directly

## Related
- [Game Theory & Grundy Concept](../Concepts/Game_Theory_Grundy.md)
- [Problem 23: Stone Game (Nim)](23_Stone_Game_Nim.md)
- [Problem 25: Composite Game](25_Composite_Game.md)
