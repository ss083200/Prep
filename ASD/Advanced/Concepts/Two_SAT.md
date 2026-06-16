# 2-SAT (2-Satisfiability)

> **When to use:** Given constraints of the form "either A or B must be true" (clauses with exactly 2 literals), determine if a satisfying assignment exists and find one. Solvable in O(V+E) using SCC!

---

## 1. The Problem

A **2-SAT** formula is a conjunction (AND) of clauses, each with exactly 2 literals:

```
(x₁ ∨ x₂) ∧ (¬x₁ ∨ x₃) ∧ (x₂ ∨ ¬x₃) ∧ (¬x₂ ∨ ¬x₃)

Question: Can we assign TRUE/FALSE to x₁, x₂, x₃ to make ALL clauses true?
```

```
╔══════════════════════════════════════════════════════════════════╗
║  WHY IS 2-SAT SPECIAL?                                          ║
║                                                                  ║
║  3-SAT is NP-Complete (no polynomial algorithm known).          ║
║  2-SAT is solvable in POLYNOMIAL TIME — O(V+E) — because      ║
║  each clause (a ∨ b) is equivalent to implications:             ║
║    ¬a → b  AND  ¬b → a                                        ║
║                                                                  ║
║  Build an implication graph → find SCCs → check consistency.    ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. The Implication Graph

Every clause `(a ∨ b)` means "if not a, then must b" AND "if not b, then must a":

```
Clause (a ∨ b) generates two implications:
  ¬a → b     (if a is false, b must be true)
  ¬b → a     (if b is false, a must be true)
```

### Converting common constraints to implications:

| Constraint | Meaning | Implications |
|-----------|---------|--------------|
| (a ∨ b) | at least one true | ¬a→b, ¬b→a |
| (¬a ∨ b) | a implies b | a→b, ¬b→¬a |
| (a ∨ a) = a must be true | force a | ¬a→a |
| (¬a ∨ ¬a) = a must be false | force ¬a | a→¬a |
| a ⊕ b (exactly one true) | XOR | (a∨b) ∧ (¬a∨¬b) |
| a = b (both same) | equivalence | (a∨¬b) ∧ (¬a∨b) |
| at most one of a,b | | (¬a∨¬b) |

---

## 3. Visual Example

```
Formula: (x₁ ∨ x₂) ∧ (¬x₁ ∨ x₃) ∧ (¬x₂ ∨ ¬x₃)

Variables: x₁, x₂, x₃ (nodes: x₁, ¬x₁, x₂, ¬x₂, x₃, ¬x₃)

Implications:
  (x₁ ∨ x₂):   ¬x₁ → x₂,  ¬x₂ → x₁
  (¬x₁ ∨ x₃):  x₁ → x₃,   ¬x₃ → ¬x₁
  (¬x₂ ∨ ¬x₃): x₂ → ¬x₃,  x₃ → ¬x₂

Implication graph:
  ¬x₁ → x₂ → ¬x₃ → ¬x₁    (cycle! ¬x₁, x₂, ¬x₃ are in same SCC)
  ¬x₂ → x₁ → x₃ → ¬x₂     (cycle! ¬x₂, x₁, x₃ are in same SCC)

SCC 1: {¬x₁, x₂, ¬x₃}
SCC 2: {x₁, ¬x₂, x₃}

Check: Is any xᵢ in the same SCC as ¬xᵢ?
  x₁ in SCC2, ¬x₁ in SCC1 → different ✓
  x₂ in SCC1(as x₂), ¬x₂ in SCC2 → different ✓
  x₃ in SCC2, ¬x₃ in SCC1 → different ✓
  
SATISFIABLE! ✓

Assignment: For each variable, pick the literal whose SCC has HIGHER 
topological order (processed later in Kosaraju/Tarjan).
  SCC order: SCC1 < SCC2 (SCC2 comes after in topo order)
  x₁: x₁ is in SCC2 (higher order) → x₁ = TRUE
  x₂: x₂ is in SCC1 (lower order), ¬x₂ in SCC2 → x₂ = FALSE
  x₃: x₃ is in SCC2 (higher order) → x₃ = TRUE

Verify: (T∨F)=T ∧ (F∨T)=T ∧ (T∨F)=T → ALL TRUE ✓
```

---

## 4. Algorithm

```
1. Build implication graph (2N nodes: xᵢ and ¬xᵢ for each variable)
2. Find all SCCs (using Tarjan's or Kosaraju's algorithm)
3. Check: if any variable xᵢ is in the same SCC as ¬xᵢ → UNSATISFIABLE
4. Otherwise: SATISFIABLE. Assign values based on SCC topological order.
```

---

## 5. Complete Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

struct TwoSAT {
    int n;  // number of variables (0-indexed)
    vector<vector<int>> adj, radj;  // implication graph and reverse
    vector<int> order, comp;
    vector<bool> visited;
    
    // Node numbering: variable i → node 2*i (true), node 2*i+1 (false)
    // Negation: negate(x) = x^1
    
    TwoSAT(int n) : n(n), adj(2*n), radj(2*n), comp(2*n), visited(2*n) {}
    
    // Add clause (a ∨ b) where a and b are literals
    // Literal for "xᵢ is true" = 2*i, "xᵢ is false" = 2*i+1
    void addClause(int a, int b) {
        // ¬a → b
        adj[a ^ 1].push_back(b);
        radj[b].push_back(a ^ 1);
        // ¬b → a
        adj[b ^ 1].push_back(a);
        radj[a].push_back(b ^ 1);
    }
    
    // Helper: literal for "variable i is true"
    int var(int i) { return 2 * i; }
    // Helper: literal for "variable i is false"  
    int neg(int i) { return 2 * i + 1; }
    
    // Force variable i to be true
    void forceTrue(int i) { addClause(var(i), var(i)); }
    // Force variable i to be false
    void forceFalse(int i) { addClause(neg(i), neg(i)); }
    
    // ─── Kosaraju's SCC ──────────────────────────────────────────
    void dfs1(int v) {
        visited[v] = true;
        for (int u : adj[v])
            if (!visited[u]) dfs1(u);
        order.push_back(v);
    }
    
    void dfs2(int v, int c) {
        comp[v] = c;
        for (int u : radj[v])
            if (comp[u] == -1) dfs2(u, c);
    }
    
    // ─── Solve: returns true if satisfiable ──────────────────────
    bool solve() {
        fill(visited.begin(), visited.end(), false);
        order.clear();
        
        // First pass: compute finish order
        for (int i = 0; i < 2 * n; i++)
            if (!visited[i]) dfs1(i);
        
        // Second pass: assign SCCs in reverse finish order
        fill(comp.begin(), comp.end(), -1);
        int c = 0;
        for (int i = 2 * n - 1; i >= 0; i--)
            if (comp[order[i]] == -1)
                dfs2(order[i], c++);
        
        // Check satisfiability
        for (int i = 0; i < n; i++)
            if (comp[2*i] == comp[2*i+1])
                return false;  // xᵢ and ¬xᵢ in same SCC
        
        return true;
    }
    
    // ─── Get assignment (call after solve() returns true) ────────
    vector<bool> getAssignment() {
        vector<bool> assignment(n);
        for (int i = 0; i < n; i++) {
            // Variable is TRUE if its FALSE-literal has smaller comp number
            // (earlier in topological order → gets "overridden")
            assignment[i] = comp[2*i] > comp[2*i+1];
        }
        return assignment;
    }
};
```

---

## 6. Walkthrough

```
Problem: 3 friends decide on activities.
  - Friend 0 and Friend 1 can't both stay home (x₀ ∨ x₁)
  - Friend 1 and Friend 2 can't both go out (¬x₁ ∨ ¬x₂)
  - At least one of Friend 0, Friend 2 goes out (x₀ ∨ x₂)

Variables: x₀, x₁, x₂ (true = go out, false = stay home)

Clauses:
  (x₀ ∨ x₁): addClause(0, 2)     // var(0)=0, var(1)=2
  (¬x₁ ∨ ¬x₂): addClause(3, 5)   // neg(1)=3, neg(2)=5
  (x₀ ∨ x₂): addClause(0, 4)     // var(0)=0, var(2)=4

Implication graph (6 nodes: 0=x₀, 1=¬x₀, 2=x₁, 3=¬x₁, 4=x₂, 5=¬x₂):
  Clause 1: ¬x₀(1)→x₁(2), ¬x₁(3)→x₀(0)
  Clause 2: x₁(2)→¬x₂(5), x₂(4)→¬x₁(3)
  Clause 3: ¬x₀(1)→x₂(4), ¬x₂(5)→x₀(0)

Edges: 1→2, 3→0, 2→5, 4→3, 1→4, 5→0

SCCs (via Kosaraju's):
  SCC analysis... nodes 1,2,5 form path 1→2→5→0 (not cycle)
  Actually: 1→2→5→0 (chain), 1→4→3→0 (chain)
  No cycles → each node is its own SCC (or check more carefully)
  
  After Kosaraju: all different comps → satisfiable!
  
  Assignment based on comp order:
  comp[0]=? comp[1]=? ... 
  x₀ TRUE, x₁ TRUE, x₂ FALSE (or another valid assignment)
  
  Verify: (T∨T)∧(F∨T)∧(T∨F) = T∧T∧T = T ✓
```

---

## 7. Common Constraint Patterns

```cpp
// "At least one of a, b is true"
sat.addClause(sat.var(a), sat.var(b));

// "At most one of a, b is true" (not both)
sat.addClause(sat.neg(a), sat.neg(b));

// "Exactly one of a, b is true" (XOR)
sat.addClause(sat.var(a), sat.var(b));   // at least one
sat.addClause(sat.neg(a), sat.neg(b));   // at most one

// "a implies b" (if a then b)
sat.addClause(sat.neg(a), sat.var(b));   // ¬a ∨ b

// "a and b are equal" (both true or both false)
sat.addClause(sat.neg(a), sat.var(b));   // a→b
sat.addClause(sat.var(a), sat.neg(b));   // ¬a→¬b (equiv: b→a)

// "a must be true"
sat.forceTrue(a);  // adds (a ∨ a)

// "a must be false"
sat.forceFalse(a); // adds (¬a ∨ ¬a)
```

---

## 8. Typical Applications

| Problem | 2-SAT Formulation |
|---------|-------------------|
| Graph coloring with 2 colors | Each node: xᵢ = color. Edge (i,j): (xᵢ∨xⱼ)∧(¬xᵢ∨¬xⱼ) = XOR |
| Schedule: each event has 2 time slots | xᵢ = which slot. Conflicts: can't both be slot A |
| Network: each wire ON or OFF | Constraints between adjacent wires |
| Placing items: each has 2 possible positions | Conflict if same position |

---

## 9. Complexity

| Operation | Time |
|-----------|------|
| Build implication graph | O(clauses) |
| Find SCCs (Kosaraju/Tarjan) | O(V + E) = O(N + clauses) |
| Check + get assignment | O(N) |
| **Total** | **O(N + clauses)** |

---

## 10. Common Mistakes

1. **Wrong negation** — Literal x = 2i, its negation is 2i+1 (XOR with 1). Don't confuse with variable index.

2. **Forgetting both implications per clause** — Each clause (a∨b) requires TWO edges: ¬a→b AND ¬b→a.

3. **Wrong assignment extraction** — After SCC, variable is TRUE if `comp[2i] > comp[2i+1]` (Kosaraju gives topo order where higher = later = "wins").

4. **Not handling forced variables** — "x must be true" is clause (x∨x), which gives ¬x→x.

---

## 11. Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  WHEN TO USE 2-SAT:                                             ║
║                                                                  ║
║  ✓ Boolean variables with at-most-2-literal clauses            ║
║  ✓ "Either A or B" type constraints                            ║
║  ✓ Implication constraints (if A then B)                        ║
║  ✓ Conflict constraints (A and B can't both be true)           ║
║                                                                  ║
║  ✗ Clauses with 3+ literals → NP-Complete (3-SAT)             ║
║  ✗ "Exactly one of A,B,C" with 3 variables needs tricks       ║
║  ✗ Optimization (maximize satisfied clauses) → MAX-SAT (NP)   ║
║                                                                  ║
║  KEY INSIGHT: If your problem has binary choices with pairwise  ║
║  constraints, think 2-SAT!                                      ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [CF 228E — The Road to Berland is Paved with Good Intentions](https://codeforces.com/contest/228/problem/E) — Classic 2-SAT
- [CF 776D — The Door Problem](https://codeforces.com/contest/776/problem/D) — 2-SAT with switches
- [CF 1239D — Catowice City](https://codeforces.com/contest/1239/problem/D) — 2-SAT + SCC
- [CSES — Giant Pizza](https://cses.fi/problemset/task/1684) — Template 2-SAT

## Related Files
- [Network Flow (Dinic's)](Network_Flow_Dinics.md) — Another constraint satisfaction approach
- [Bipartite Matching](Bipartite_Matching_Hungarian.md) — Related graph technique
