# Bipartite Matching & Hungarian Algorithm

> **When to use:** Find maximum matching in bipartite graphs, or find minimum-cost perfect matching (assignment problem). The Hungarian algorithm solves the **weighted** assignment problem in O(N³).

---

## 1. Bipartite Matching — The Problem

Given a bipartite graph (two sets of nodes, edges only between sets), find the **maximum number of edges** such that no node is used twice.

```
Left:  {L1, L2, L3}    Right: {R1, R2, R3}
Edges: L1-R1, L1-R2, L2-R2, L3-R3

Maximum matching:
  L1─R1, L2─R2, L3─R3  (size 3, perfect matching!)
  
OR: L1─R2, L3─R3 (size 2, not maximum)
```

```
╔══════════════════════════════════════════════════════════════════╗
║  APPLICATIONS:                                                   ║
║  - Job assignment (workers to tasks)                            ║
║  - Pairing problems                                              ║
║  - Minimum vertex cover in bipartite graphs (König's theorem)   ║
║  - Maximum independent set in bipartite graphs                  ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. Simple Augmenting Path (Kuhn's Algorithm) — O(VE)

The simplest approach: repeatedly find **augmenting paths** using DFS.

```
╔══════════════════════════════════════════════════════════════════╗
║  AUGMENTING PATH:                                               ║
║  An alternating path (unmatched→matched→unmatched→...) that    ║
║  starts and ends at unmatched nodes.                            ║
║                                                                  ║
║  If such a path exists, flip all edges (matched↔unmatched)     ║
║  → matching size increases by 1!                                ║
║                                                                  ║
║  If NO augmenting path exists → matching is MAXIMUM.           ║
╚══════════════════════════════════════════════════════════════════╝
```

### Visual:
```
Current matching: L1─R2, L2─(unmatched)

L1 ── R1          L1 ── R1
L1 ═══ R2   →→→   L1 ── R2    (═══ means matched)
L2 ── R2          L2 ═══ R2
                   L1 ═══ R1   
                   
Augmenting path: L2 → R2 → L1 → R1
  L2(unmatched) → R2(matched to L1) → L1 → R1(unmatched)
  Flip: L2═R2, L1═R1. Matching size: 1 → 2!
```

---

## 3. Kuhn's Algorithm Implementation

```cpp
struct BipartiteMatching {
    int n, m;  // left size, right size
    vector<vector<int>> adj;  // adj[left_node] = list of right nodes
    vector<int> matchL, matchR;  // matchL[i] = right node matched to left i
    vector<bool> used;
    
    BipartiteMatching(int n, int m) : n(n), m(m), adj(n), 
                                       matchL(n, -1), matchR(m, -1) {}
    
    void addEdge(int u, int v) {  // u in left, v in right
        adj[u].push_back(v);
    }
    
    // Try to find augmenting path from left node v
    bool dfs(int v) {
        for (int to : adj[v]) {
            if (!used[to]) {
                used[to] = true;
                // If right node is unmatched, or we can re-route its match
                if (matchR[to] == -1 || dfs(matchR[to])) {
                    matchL[v] = to;
                    matchR[to] = v;
                    return true;
                }
            }
        }
        return false;
    }
    
    int maxMatching() {
        int result = 0;
        for (int v = 0; v < n; v++) {
            used.assign(m, false);
            if (dfs(v)) result++;
        }
        return result;
    }
};
```

---

## 4. Hopcroft-Karp Algorithm — O(E√V)

Faster than Kuhn's: finds multiple augmenting paths in each phase using BFS + DFS.

```cpp
struct HopcroftKarp {
    int n, m;
    vector<vector<int>> adj;
    vector<int> matchL, matchR, dist;
    
    HopcroftKarp(int n, int m) : n(n), m(m), adj(n), 
                                  matchL(n, -1), matchR(m, -1), dist(n) {}
    
    void addEdge(int u, int v) { adj[u].push_back(v); }
    
    // BFS: find shortest augmenting path length
    bool bfs() {
        queue<int> q;
        for (int u = 0; u < n; u++) {
            if (matchL[u] == -1) {
                dist[u] = 0;
                q.push(u);
            } else {
                dist[u] = INT_MAX;
            }
        }
        
        bool found = false;
        while (!q.empty()) {
            int u = q.front(); q.pop();
            for (int v : adj[u]) {
                int w = matchR[v];  // partner of v
                if (w == -1) {
                    found = true;  // found augmenting path endpoint
                } else if (dist[w] == INT_MAX) {
                    dist[w] = dist[u] + 1;
                    q.push(w);
                }
            }
        }
        return found;
    }
    
    // DFS: augment along shortest paths
    bool dfs(int u) {
        for (int v : adj[u]) {
            int w = matchR[v];
            if (w == -1 || (dist[w] == dist[u] + 1 && dfs(w))) {
                matchL[u] = v;
                matchR[v] = u;
                return true;
            }
        }
        dist[u] = INT_MAX;  // mark as dead end
        return false;
    }
    
    int maxMatching() {
        int matching = 0;
        while (bfs()) {
            for (int u = 0; u < n; u++) {
                if (matchL[u] == -1 && dfs(u))
                    matching++;
            }
        }
        return matching;
    }
};
```

---

## 5. The Hungarian Algorithm — Weighted Assignment O(N³)

For the **assignment problem**: given an N×N cost matrix, assign each worker to exactly one job to minimize total cost.

```
         Job1  Job2  Job3
Worker1:  9     2     7
Worker2:  6     4     3
Worker3:  5     8     1

Optimal: W1→J2(2), W2→J1(6), W3→J3(1) = 9
OR:      W1→J2(2), W2→J3(3), W3→J1(5) = 10
Minimum cost assignment = 9
```

---

## 6. Hungarian Algorithm — The Idea

```
╔══════════════════════════════════════════════════════════════════╗
║  HUNGARIAN ALGORITHM (Potential Method):                         ║
║                                                                  ║
║  Maintain potentials u[i] (for workers) and v[j] (for jobs).   ║
║  Reduced cost: cost[i][j] - u[i] - v[j] ≥ 0 always           ║
║  "Tight" edges: cost[i][j] - u[i] - v[j] = 0                 ║
║                                                                  ║
║  Algorithm:                                                      ║
║  1. For each worker, find an augmenting path in the graph of   ║
║     tight edges using shortest-path-like BFS                    ║
║  2. If stuck, adjust potentials to create new tight edges       ║
║  3. When augmenting path found, augment the matching            ║
║                                                                  ║
║  After N iterations: complete assignment on tight edges only.   ║
║  Since tight edges have reduced cost 0, the total cost =        ║
║  sum of potentials, which equals minimum cost.                  ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 7. Hungarian Algorithm — Implementation

```cpp
// Hungarian Algorithm for minimum cost assignment
// cost[i][j] = cost of assigning worker i to job j
// Returns minimum total cost and the assignment

struct Hungarian {
    int n;
    vector<vector<long long>> cost;
    vector<long long> u, v;  // potentials
    vector<int> matchL, matchR;  // matching
    
    Hungarian(int n, vector<vector<long long>>& cost) 
        : n(n), cost(cost), u(n+1), v(n+1), matchL(n+1, 0), matchR(n+1, 0) {}
    
    long long solve() {
        // 1-indexed for convenience
        for (int i = 1; i <= n; i++) {
            // Add worker i to the matching
            vector<long long> dist(n + 1, LLONG_MAX);
            vector<bool> used(n + 1, false);
            vector<int> prev(n + 1, 0);
            
            matchR[0] = i;  // "virtual" job 0 matched to worker i
            int j0 = 0;     // start from virtual job
            
            do {
                used[j0] = true;
                int i0 = matchR[j0];
                long long delta = LLONG_MAX;
                int j1 = 0;
                
                for (int j = 1; j <= n; j++) {
                    if (!used[j]) {
                        long long cur = cost[i0-1][j-1] - u[i0] - v[j];
                        if (cur < dist[j]) {
                            dist[j] = cur;
                            prev[j] = j0;
                        }
                        if (dist[j] < delta) {
                            delta = dist[j];
                            j1 = j;
                        }
                    }
                }
                
                // Update potentials
                for (int j = 0; j <= n; j++) {
                    if (used[j]) {
                        u[matchR[j]] += delta;
                        v[j] -= delta;
                    } else {
                        dist[j] -= delta;
                    }
                }
                
                j0 = j1;
            } while (matchR[j0] != 0);
            
            // Augment along the path
            do {
                int j1 = prev[j0];
                matchR[j0] = matchR[j1];
                matchL[matchR[j0]] = j0;
                j0 = j1;
            } while (j0 != 0);
        }
        
        // Total cost = -v[0] (or sum of cost[i][matchL[i]])
        long long totalCost = 0;
        for (int i = 1; i <= n; i++)
            totalCost += cost[i-1][matchL[i]-1];
        return totalCost;
    }
    
    // Get assignment: worker i (0-indexed) assigned to job matchL[i+1]-1
    vector<int> getAssignment() {
        vector<int> assignment(n);
        for (int i = 1; i <= n; i++)
            assignment[i-1] = matchL[i] - 1;
        return assignment;
    }
};
```

---

## 8. Walkthrough: Hungarian Algorithm

```
Cost matrix:
       J0  J1  J2
  W0: [ 9   2   7]
  W1: [ 6   4   3]
  W2: [ 5   8   1]

Initial potentials: u = [0,0,0], v = [0,0,0]

─── Add Worker 0 ───
Find shortest path from W0 to unmatched job:
  Reduced costs for W0: [9-0-0, 2-0-0, 7-0-0] = [9, 2, 7]
  Minimum = 2 at J1
  Adjust potentials: u[0]+=2, v[1]-=2
  u=[2,0,0], v=[0,-2,0]
  Match: W0─J1

─── Add Worker 1 ───
Reduced costs for W1: [6-0-0, 4-0-(-2), 3-0-0] = [6, 6, 3]
  Minimum = 3 at J2
  Adjust potentials: u[1]+=3, v[2]-=3
  u=[2,3,0], v=[0,-2,-3]
  Match: W0─J1, W1─J2

─── Add Worker 2 ───
Reduced costs for W2: [5-0-0, 8-0-(-2), 1-0-(-3)] = [5, 10, 4]
  Minimum = 4 at J2, but J2 is taken by W1!
  
  Follow augmenting path: W2→J2→W1→?
  From W1 (displaced): reduced costs = [6-3-0, 4-3-(-2), 0 (J2 used)] = [3, 3, -]
  Min from W1: tie at 3, take J0
  
  Adjust potentials, augment:
  W2─J2 → displaced W1 → W1─J0
  
  Final: W0─J1(cost 2), W1─J0(cost 6), W2─J2(cost 1)
  Total = 2 + 6 + 1 = 9 ✓ (optimal!)
```

---

## 9. König's Theorem — Matching ↔ Vertex Cover

```
╔══════════════════════════════════════════════════════════════════╗
║  KÖNIG'S THEOREM (bipartite graphs only):                       ║
║                                                                  ║
║  Maximum Matching = Minimum Vertex Cover                        ║
║                                                                  ║
║  Corollary:                                                      ║
║  Maximum Independent Set = N - Maximum Matching                 ║
║  Minimum Edge Cover = N - Maximum Matching                      ║
║                                                                  ║
║  To FIND the minimum vertex cover:                              ║
║  1. Find max matching                                            ║
║  2. From unmatched left nodes, find all reachable nodes via     ║
║     alternating paths                                            ║
║  3. Cover = (left nodes NOT in reachable set) ∪                ║
║             (right nodes IN reachable set)                       ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 10. Comparison of Algorithms

| Algorithm | Problem | Time | Notes |
|-----------|---------|------|-------|
| Kuhn's DFS | Max matching (unweighted) | O(VE) | Simplest |
| Hopcroft-Karp | Max matching (unweighted) | O(E√V) | Faster |
| Dinic's flow | Max matching | O(E√V) | Same as HK on bipartite |
| **Hungarian** | **Min-cost matching** | **O(N³)** | Weighted |
| Min-cost flow | Min-cost matching (general) | O(VE × flow) | More general |

---

## 11. Common Mistakes

1. **Kuhn's: Not resetting visited array** — Must reset `used[]` for EACH starting node in the outer loop.

2. **Hungarian: Using 0-indexed vs 1-indexed** — The virtual job trick requires 1-indexing. Off-by-one is the #1 bug.

3. **Confusing max matching with perfect matching** — Max matching might not use all nodes. Perfect matching requires |L|=|R| and all matched.

4. **Applying König's to non-bipartite graphs** — König's theorem is FALSE for general graphs!

5. **Hungarian for maximization** — Negate all costs (or subtract from max value) to convert max to min.

---

## 12. Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  WHICH MATCHING ALGORITHM?                                      ║
║                                                                  ║
║  Bipartite, unweighted, small (N≤1000):                         ║
║    → Kuhn's O(VE) — simplest code                              ║
║                                                                  ║
║  Bipartite, unweighted, large (N≤100000):                       ║
║    → Hopcroft-Karp O(E√V) or Dinic's flow                     ║
║                                                                  ║
║  Bipartite, weighted (assignment):                               ║
║    → Hungarian O(N³)                                            ║
║                                                                  ║
║  General graph (non-bipartite), unweighted:                      ║
║    → Blossom algorithm O(V³) — much harder                     ║
║                                                                  ║
║  Need min-cost + additional constraints:                         ║
║    → Min-cost max-flow                                           ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [CSES — Maximum Matching](https://cses.fi/problemset/task/1696) — Template bipartite matching
- [CF 1139E — Maximize Mex](https://codeforces.com/contest/1139/problem/E) — Matching with deletions
- [LC 1595 — Min Cost to Connect Two Groups](https://leetcode.com/problems/minimum-cost-to-connect-two-groups-of-points/) — Hungarian
- [SPOJ ASSIGNMENT](https://www.spoj.com/problems/BABY/) — Classic assignment problem

## Related Files
- [Network Flow (Dinic's)](Network_Flow_Dinics.md) — General max flow
- [2-SAT](Two_SAT.md) — Another constraint satisfaction approach
