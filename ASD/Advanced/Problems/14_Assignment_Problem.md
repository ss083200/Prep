# Problem 14: Assignment Problem (Hungarian Algorithm)

## Problem Statement
Given N workers and N jobs, with a cost matrix `cost[i][j]` = cost of assigning worker i to job j, find a **minimum cost assignment** where each worker gets exactly one job and each job goes to exactly one worker.

**Constraints:** N ≤ 300, costs can be negative

---

## Why Hungarian?
Brute force checks N! permutations. Hungarian algorithm solves it in O(N³) using potential functions and augmenting paths.

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  HUNGARIAN ALGORITHM (potential method):                        ║
║                                                                  ║
║  Maintain potentials u[i] (for rows) and v[j] (for columns)   ║
║  such that: u[i] + v[j] ≤ cost[i][j] for all i,j            ║
║                                                                  ║
║  An edge (i,j) is "tight" if u[i] + v[j] = cost[i][j].       ║
║  The optimal assignment only uses tight edges.                  ║
║                                                                  ║
║  Algorithm: assign workers one by one. For each new worker:    ║
║  1. Try to find augmenting path using only tight edges         ║
║  2. If stuck: adjust potentials to create new tight edges      ║
║  3. Repeat until augmenting path found                         ║
║                                                                  ║
║  Total: O(N) workers × O(N²) per worker = O(N³)              ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Cost matrix:
       Job A  Job B  Job C
W1:     9      2      7
W2:     6      4      3
W3:     5      8      1

Step 1: Row reduction (subtract row min):
  W1: 9-2=7, 2-2=0, 7-2=5   → u[1]=2
  W2: 6-3=3, 4-3=1, 3-3=0   → u[2]=3
  W3: 5-1=4, 8-1=7, 1-1=0   → u[3]=1

Reduced:     A  B  C
  W1:        7  0  5
  W2:        3  1  0
  W3:        4  7  0

Step 2: Column reduction (subtract col min):
  Col A: min=3 → v[A]=3
  Col B: min=0 → v[B]=0
  Col C: min=0 → v[C]=0

Reduced:     A  B  C
  W1:        4  0  5
  W2:        0  1  0
  W3:        1  7  0

Tight edges (zeros): W1-B, W2-A, W2-C, W3-C

Try matching on tight edges:
  W1→B ✓
  W2→A ✓ (or C)
  W3→C ✓ (conflict with W2 if W2 chose C)
  If W2→A, W3→C: assignment = {W1-B, W2-A, W3-C}
  
Cost = 2 + 6 + 1 = 9 (optimal!)
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

// Hungarian algorithm O(N^3) — 1-indexed version
// Finds min-cost perfect matching in N×N cost matrix
struct Hungarian {
    int n;
    vector<vector<long long>> cost;
    vector<long long> u, v;  // potentials
    vector<int> matchL, matchR;  // matchL[i] = job assigned to worker i
    
    Hungarian(int n, vector<vector<long long>>& c) : n(n), cost(c), 
        u(n+1, 0), v(n+1, 0), matchL(n+1, 0), matchR(n+1, 0) {}
    
    long long solve() {
        // Process workers 1..n one by one
        for (int i = 1; i <= n; i++) {
            vector<long long> dist(n + 1, LLONG_MAX);
            vector<bool> used(n + 1, false);
            vector<int> prev(n + 1, 0);
            
            matchR[0] = i;  // virtual "column 0" trick
            int j0 = 0;  // start from virtual column
            
            do {
                used[j0] = true;
                int i0 = matchR[j0];
                long long delta = LLONG_MAX;
                int j1 = 0;
                
                for (int j = 1; j <= n; j++) {
                    if (used[j]) continue;
                    long long cur = cost[i0][j] - u[i0] - v[j];
                    if (cur < dist[j]) {
                        dist[j] = cur;
                        prev[j] = j0;
                    }
                    if (dist[j] < delta) {
                        delta = dist[j];
                        j1 = j;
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
            while (j0) {
                int j1 = prev[j0];
                matchR[j0] = matchR[j1];
                matchL[matchR[j0]] = j0;
                j0 = j1;
            }
        }
        
        // Compute total cost
        long long totalCost = 0;
        for (int i = 1; i <= n; i++) {
            totalCost += cost[i][matchL[i]];
        }
        return totalCost;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n;
    cin >> n;
    
    // 1-indexed cost matrix
    vector<vector<long long>> cost(n + 1, vector<long long>(n + 1));
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= n; j++)
            cin >> cost[i][j];
    
    Hungarian hung(n, cost);
    long long minCost = hung.solve();
    
    cout << minCost << "\n";
    
    // Print assignment
    for (int i = 1; i <= n; i++)
        cout << i << " → " << hung.matchL[i] << "\n";
    
    return 0;
}
```

---

## Complexity
| Property | Value |
|----------|-------|
| Time | O(N³) |
| Space | O(N²) |
| Works for | Min-cost (negate for max-cost) |

---

## Key Takeaways
- Hungarian solves min-cost perfect matching in bipartite graphs in O(N³)
- The potential method (u, v arrays) maintains dual feasibility
- For **maximum-cost** matching: negate all costs, run Hungarian, negate answer
- For **rectangular** matrices (N≠M): pad with zeros to make square
- This is fundamentally different from Hopcroft-Karp (which finds max-cardinality, not min-cost)

## Related
- [Hungarian Algorithm Concept](../Concepts/Bipartite_Matching_Hungarian.md)
- [Problem 12: Max Bipartite Matching](12_Max_Bipartite_Matching.md)
