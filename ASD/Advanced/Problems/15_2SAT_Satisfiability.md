# Problem 15: 2-SAT Satisfiability

## Problem Statement
Given N boolean variables and M clauses, each of the form `(xᵢ ∨ xⱼ)` where each literal can be positive or negated, determine if there exists an assignment satisfying ALL clauses. If yes, output one valid assignment.

**Constraints:** N ≤ 10⁵, M ≤ 2×10⁵

---

## Why 2-SAT?
General SAT is NP-complete, but 2-SAT (exactly 2 literals per clause) is solvable in O(N+M) using the implication graph and SCC decomposition!

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  2-SAT via IMPLICATION GRAPH:                                   ║
║                                                                  ║
║  Each clause (a ∨ b) = two implications: (¬a → b) AND (¬b → a)║
║                                                                  ║
║  Build directed graph:                                          ║
║    Node 2i = variable xᵢ (true)                               ║
║    Node 2i+1 = variable ¬xᵢ (false)                           ║
║    Edge from ¬a to b, and from ¬b to a                         ║
║                                                                  ║
║  Find SCCs (Tarjan's or Kosaraju's):                           ║
║    UNSATISFIABLE if any variable and its negation are in same SCC║
║    (xᵢ and ¬xᵢ in same SCC means xᵢ → ¬xᵢ → xᵢ → ... cycle)║
║                                                                  ║
║  Extract assignment: in topological order of SCCs,             ║
║    if comp[xᵢ] > comp[¬xᵢ] → xᵢ = TRUE                     ║
║    (the SCC reached LATER in reverse topo order wins)          ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Variables: x₁, x₂, x₃
Clauses: (x₁ ∨ x₂), (¬x₁ ∨ x₃), (¬x₂ ∨ ¬x₃), (x₂ ∨ x₃)

Implications:
  (x₁ ∨ x₂)    → ¬x₁→x₂, ¬x₂→x₁
  (¬x₁ ∨ x₃)   → x₁→x₃, ¬x₃→¬x₁
  (¬x₂ ∨ ¬x₃)  → x₂→¬x₃, x₃→¬x₂
  (x₂ ∨ x₃)    → ¬x₂→x₃, ¬x₃→x₂

Implication graph (nodes: x₁,¬x₁,x₂,¬x₂,x₃,¬x₃):
  ¬x₁ → x₂          x₁ → x₃
  ¬x₂ → x₁          ¬x₃ → ¬x₁
  x₂ → ¬x₃          x₃ → ¬x₂
  ¬x₂ → x₃          ¬x₃ → x₂

SCCs: Let's find them...
  Starting from ¬x₁: ¬x₁→x₂→¬x₃→¬x₁? 
    ¬x₁→x₂, x₂→¬x₃, ¬x₃→¬x₁ → YES! cycle: {¬x₁, x₂, ¬x₃}
  Starting from x₁: x₁→x₃→¬x₂→x₁?
    x₁→x₃, x₃→¬x₂, ¬x₂→x₁ → YES! cycle: {x₁, x₃, ¬x₂}

Check: Is any xᵢ and ¬xᵢ in same SCC?
  x₁ in SCC{x₁, x₃, ¬x₂}, ¬x₁ in SCC{¬x₁, x₂, ¬x₃} → different ✓
  x₂ in SCC{¬x₁, x₂, ¬x₃}, ¬x₂ in SCC{x₁, x₃, ¬x₂} → different ✓
  x₃ in SCC{x₁, x₃, ¬x₂}, ¬x₃ in SCC{¬x₁, x₂, ¬x₃} → different ✓

SATISFIABLE! 

Assignment (SCC with higher topo order = TRUE):
  SCC{x₁, x₃, ¬x₂} has higher order than SCC{¬x₁, x₂, ¬x₃}
  → x₁=TRUE, x₃=TRUE, ¬x₂=TRUE (so x₂=FALSE)
  
Verify: (T∨F)=T, (F∨T)=T, (T∨F)=T, (F∨T)=T ← all satisfied ✓
Wait: (¬x₂∨¬x₃) = (T∨F) = T ✓
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

struct TwoSAT {
    int n;
    vector<vector<int>> adj, radj;
    vector<int> order, comp;
    vector<bool> visited;
    
    TwoSAT(int n) : n(n), adj(2*n), radj(2*n), comp(2*n), visited(2*n, false) {}
    
    // Clause: (a ∨ b). Literals: variable i true = 2i, false = 2i+1
    // Helper: negate literal x → x^1
    void addClause(int a, int b) {
        // (a ∨ b) → (¬a → b) and (¬b → a)
        adj[a ^ 1].push_back(b);
        adj[b ^ 1].push_back(a);
        radj[b].push_back(a ^ 1);
        radj[a].push_back(b ^ 1);
    }
    
    // Convenience: add clause with variable indices and signs
    // addClause2(i, signI, j, signJ): sign=true means positive literal
    void addClause2(int i, bool si, int j, bool sj) {
        int litA = 2 * i + (si ? 0 : 1);  // encode literal: even=positive, odd=negative
        int litB = 2 * j + (sj ? 0 : 1);
        addClause(litA, litB);
    }
    
    void dfs1(int u) {
        visited[u] = true;
        for (int v : adj[u])
            if (!visited[v]) dfs1(v);
        order.push_back(u);
    }
    
    void dfs2(int u, int c) {
        comp[u] = c;
        for (int v : radj[u])
            if (comp[v] == -1) dfs2(v, c);
    }
    
    // Returns true if satisfiable, fills assignment
    bool solve(vector<bool>& assignment) {
        // Kosaraju's SCC
        fill(visited.begin(), visited.end(), false);
        for (int i = 0; i < 2 * n; i++)
            if (!visited[i]) dfs1(i);
        
        fill(comp.begin(), comp.end(), -1);
        int numComp = 0;
        for (int i = 2 * n - 1; i >= 0; i--) {
            int u = order[i];
            if (comp[u] == -1) dfs2(u, numComp++);
        }
        
        // Check satisfiability
        assignment.resize(n);
        for (int i = 0; i < n; i++) {
            if (comp[2*i] == comp[2*i+1]) return false;  // x and ¬x in same SCC
            // Higher comp number = later in reverse topo = TRUE
            assignment[i] = (comp[2*i] > comp[2*i+1]);
        }
        return true;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n, m;
    cin >> n >> m;
    
    TwoSAT sat(n);
    
    for (int i = 0; i < m; i++) {
        int a, b;  // positive = true, negative = false
        cin >> a >> b;
        // Convert: variable |a|-1, sign = (a > 0)
        int varA = abs(a) - 1, varB = abs(b) - 1;
        bool signA = (a > 0), signB = (b > 0);
        sat.addClause2(varA, signA, varB, signB);
    }
    
    vector<bool> assignment;
    if (sat.solve(assignment)) {
        cout << "SATISFIABLE\n";
        for (int i = 0; i < n; i++)
            cout << (assignment[i] ? "TRUE" : "FALSE") << " \n"[i==n-1];
    } else {
        cout << "UNSATISFIABLE\n";
    }
    
    return 0;
}
```

---

## Complexity
| Operation | Time | Space |
|-----------|------|-------|
| Build implication graph | O(M) | O(N + M) |
| Kosaraju's SCC | O(N + M) | O(N + M) |
| Extract assignment | O(N) | O(N) |
| **Total** | **O(N + M)** | **O(N + M)** |

---

## Key Takeaways
- Each 2-SAT clause `(a ∨ b)` generates exactly 2 implications
- Literal encoding: variable i true = 2i, false = 2i+1. Negate = XOR 1
- UNSAT iff any variable shares an SCC with its negation
- Assignment: pick the literal whose SCC comes later in topological order
- Common patterns: "at most one of A,B" = (¬A ∨ ¬B), "at least one" = (A ∨ B), "exactly one" = both

## Related
- [2-SAT Concept](../Concepts/Two_SAT.md)
- [Problem 13: Min Cut Network](13_Min_Cut_Network.md)
