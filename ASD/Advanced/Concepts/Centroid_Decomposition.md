# Centroid Decomposition

> **When to use:** Problems involving **all paths in a tree** or **distance queries**. Decompose tree so every path passes through O(log N) centroids. Enables divide-and-conquer on trees.

---

## 1. What Is a Centroid?

The **centroid** of a tree is a node whose removal splits the tree into components each of size ≤ N/2.

```
╔══════════════════════════════════════════════════════════════════╗
║  FACT: Every tree has at least one centroid (at most two).      ║
║                                                                  ║
║  KEY PROPERTY: After removing the centroid, every remaining    ║
║  subtree has size ≤ N/2. This gives us balanced recursion!     ║
╚══════════════════════════════════════════════════════════════════╝
```

### Finding the centroid:
```
Tree (N=7):       1
                / | \
               2  3  4
              / \    |
             5   6   7

Subtree sizes from root 1: 
  node: 1(7) 2(3) 3(1) 4(2) 5(1) 6(1) 7(1)

For each node, max component after removal = max(N - subsize[v], max child subsize)
  Node 1: components = {3, 1, 2} → max = 3 ≤ 7/2=3.5 ✓ CENTROID
  Node 2: components = {4, 1, 1} → max = 4 > 3.5 ✗
  Node 4: components = {5, 1} → max = 5 > 3.5 ✗

Centroid = node 1
```

---

## 2. Centroid Decomposition — The Idea

Recursively:
1. Find centroid of current tree
2. Process all paths through this centroid
3. Remove centroid, recurse on each remaining subtree

```
Original Tree:          Step 1: Centroid = 1
      1                 Remove 1, get subtrees:
    / | \                 {2,5,6}  {3}  {4,7}
   2  3  4
  / \    |              Step 2: Find centroid of {2,5,6} = 2
 5   6   7                Remove 2, get {5} {6}
                        
                        Step 3: Find centroid of {4,7} = 4
                          Remove 4, get {7}

Centroid Tree (parent-child relationship):
         1              ← level 0 (root centroid)
       / | \
      2  3  4           ← level 1
     / \     \
    5   6     7         ← level 2

Height of centroid tree = O(log N) always!
(Because each subtree has ≤ N/2 nodes)
```

---

## 3. Why O(log N) Depth?

```
╔══════════════════════════════════════════════════════════════════╗
║  After removing centroid: each subtree has size ≤ N/2          ║
║  After removing next level centroids: each piece ≤ N/4         ║
║  ...                                                             ║
║  After k levels: pieces have size ≤ N/2^k                      ║
║  When N/2^k = 1 → k = log(N)                                  ║
║                                                                  ║
║  So centroid tree has depth O(log N).                           ║
║  Every node appears in at most O(log N) centroid subtrees.     ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 4. The Power — Processing All Paths

### Key insight for path counting:
Any path in the original tree either:
- Passes through the centroid → counted at this level
- Lies entirely within one subtree → handled recursively

This is **divide and conquer on trees**!

```
Count paths of length ≤ K:

       C (centroid)
      /|\
     / | \
    A  B  D   (subtrees after removing C)

Paths through C:
  - One endpoint in A, other in B (distance = dist(a,C) + dist(C,b))
  - One endpoint in A, other in D
  - One endpoint in B, other in D
  - One endpoint is C itself

Paths NOT through C:
  - Both endpoints in A → recurse on subtree A
  - Both endpoints in B → recurse on subtree B
  - Both endpoints in D → recurse on subtree D
```

---

## 5. Complete Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

struct CentroidDecomp {
    int n;
    vector<vector<pair<int,int>>> adj;  // adj[u] = {(v, weight)}
    vector<int> subsize, centroidParent;
    vector<bool> removed;
    
    CentroidDecomp(int n) : n(n), adj(n), subsize(n), 
                            centroidParent(n, -1), removed(n, false) {}
    
    void addEdge(int u, int v, int w = 1) {
        adj[u].push_back({v, w});
        adj[v].push_back({u, w});
    }
    
    // ─── Compute subtree sizes (ignoring removed nodes) ──────────
    void calcSize(int v, int parent) {
        subsize[v] = 1;
        for (auto [u, w] : adj[v]) {
            if (u == parent || removed[u]) continue;
            calcSize(u, v);
            subsize[v] += subsize[u];
        }
    }
    
    // ─── Find centroid of component containing v ─────────────────
    int findCentroid(int v, int parent, int treeSize) {
        for (auto [u, w] : adj[v]) {
            if (u == parent || removed[u]) continue;
            if (subsize[u] > treeSize / 2)
                return findCentroid(u, v, treeSize);
        }
        return v;
    }
    
    // ─── Build centroid decomposition ────────────────────────────
    void build(int v = 0) {
        calcSize(v, -1);
        int centroid = findCentroid(v, -1, subsize[v]);
        removed[centroid] = true;
        
        // Process all paths through centroid (problem-specific)
        // processPathsThrough(centroid);
        
        // Recurse on each remaining subtree
        for (auto [u, w] : adj[centroid]) {
            if (removed[u]) continue;
            build(u);
            // Set centroid parent for the recursive centroid
            // (done inside recursive call's centroid)
        }
    }
    
    // Build and return centroid tree parent array
    int decompose(int v) {
        calcSize(v, -1);
        int centroid = findCentroid(v, -1, subsize[v]);
        removed[centroid] = true;
        
        for (auto [u, w] : adj[centroid]) {
            if (removed[u]) continue;
            int childCentroid = decompose(u);
            centroidParent[childCentroid] = centroid;
        }
        
        return centroid;
    }
};
```

---

## 6. Classic Application: Count Paths of Length K

```cpp
// Count pairs (u,v) with distance exactly K in an unweighted tree

struct CountPathsK {
    int n, K;
    vector<vector<int>> adj;
    vector<int> subsize;
    vector<bool> removed;
    long long answer = 0;
    
    // ... (standard centroid setup)
    
    // Collect distances from centroid to all nodes in its component
    void getDists(int v, int parent, int dist, vector<int>& dists) {
        dists.push_back(dist);
        for (int u : adj[v]) {
            if (u == parent || removed[u]) continue;
            getDists(u, v, dist + 1, dists);
        }
    }
    
    // Count pairs with sum = K using two pointers
    long long countPairs(vector<int>& dists) {
        sort(dists.begin(), dists.end());
        long long cnt = 0;
        int lo = 0, hi = (int)dists.size() - 1;
        while (lo < hi) {
            if (dists[lo] + dists[hi] == K) {
                // Count duplicates
                if (dists[lo] == dists[hi]) {
                    long long m = hi - lo + 1;
                    cnt += m * (m - 1) / 2;
                    break;
                }
                int cntLo = 1, cntHi = 1;
                while (lo + cntLo < hi && dists[lo + cntLo] == dists[lo]) cntLo++;
                while (hi - cntHi > lo && dists[hi - cntHi] == dists[hi]) cntHi++;
                cnt += (long long)cntLo * cntHi;
                lo += cntLo;
                hi -= cntHi;
            } else if (dists[lo] + dists[hi] < K) lo++;
            else hi--;
        }
        return cnt;
    }
    
    void solve(int v) {
        calcSize(v, -1);
        int centroid = findCentroid(v, -1, subsize[v]);
        removed[centroid] = true;
        
        // Count ALL paths through centroid with length K
        // Method: collect dists from each subtree, use inclusion-exclusion
        
        vector<int> allDists = {0};  // distance 0 for centroid itself
        
        for (int u : adj[centroid]) {
            if (removed[u]) continue;
            vector<int> subtreeDists;
            getDists(u, centroid, 1, subtreeDists);
            
            // Subtract: paths within same subtree (will be double-counted)
            // Actually, better approach: add subtree dists one by one
            // and count new pairs formed with previously added dists
            
            // Simpler: count pairs in (allDists ∪ subtreeDists) - pairs in allDists
            // Or use the standard "add one subtree at a time" technique:
            for (int d : subtreeDists) {
                if (K - d >= 0) {
                    // Count how many in allDists have distance = K - d
                    // (Use a frequency map for O(1) lookup)
                }
            }
            for (int d : subtreeDists)
                allDists.push_back(d);
        }
        
        // Recurse
        for (int u : adj[centroid]) {
            if (removed[u]) continue;
            solve(u);
        }
    }
};
```

### Cleaner version with frequency array:

```cpp
void solve(int v) {
    calcSize(v, -1);
    int centroid = findCentroid(v, -1, subsize[v]);
    removed[centroid] = true;
    
    // freq[d] = count of nodes at distance d from centroid (processed so far)
    vector<int> freq(n, 0);
    freq[0] = 1;  // centroid itself at distance 0
    
    for (int u : adj[centroid]) {
        if (removed[u]) continue;
        vector<int> dists;
        getDists(u, centroid, 1, dists);
        
        // Count new pairs: for each node at distance d,
        // it pairs with freq[K-d] nodes already processed
        for (int d : dists)
            if (d <= K) answer += freq[K - d];
        
        // Add this subtree's distances to freq
        for (int d : dists)
            if (d < n) freq[d]++;
    }
    
    // Clean up freq (reset to 0) — important for efficiency!
    // Don't use memset on entire array, just reset what we used
    freq[0] = 0;
    for (int u : adj[centroid]) {
        if (removed[u]) continue;
        vector<int> dists;
        getDists(u, centroid, 1, dists);
        for (int d : dists) if (d < n) freq[d] = 0;
    }
    
    // Recurse
    for (int u : adj[centroid]) {
        if (removed[u]) continue;
        solve(u);
    }
}
```

---

## 7. Walkthrough: Count Paths of Length 3

```
Tree (unweighted):     1
                     / | \
                    2  3  4
                   /|     |
                  5  6    7
                  |
                  8

N=8, K=3

STEP 1: Find centroid of whole tree
  Subtree sizes from node 1: 1(8), 2(4), 3(1), 4(2), 5(2), 6(1), 7(1), 8(1)
  Centroid = 1 (max component after removing = max(4,1,2) = 4 ≤ 8/2 = 4 ✓)
  Actually node 2 works too: max(4, 1, 2, 1) → need recheck...
  Let's say centroid = 1.

  Remove node 1. Process paths through 1:
  
  Distances from centroid(1):
    Subtree of 2: {2:1, 5:2, 6:2, 8:3}
    Subtree of 3: {3:1}
    Subtree of 4: {4:1, 7:2}
  
  Process subtree of 2 first:
    freq = {0:1} (just centroid)
    For d=1 (node 2): K-d = 3-1 = 2, freq[2]=0 → 0 pairs
    For d=2 (node 5): K-d = 1, freq[1]=0 → 0 pairs
    For d=2 (node 6): K-d = 1, freq[1]=0 → 0 pairs
    For d=3 (node 8): K-d = 0, freq[0]=1 → 1 pair! (path 8-5-2-1)
    Add to freq: freq = {0:1, 1:1, 2:2, 3:1}
  
  Process subtree of 3:
    For d=1 (node 3): K-d = 2, freq[2]=2 → 2 pairs! (3-1-2-5 and 3-1-2-6)
    Add to freq: freq[1] = 2
  
  Process subtree of 4:
    For d=1 (node 4): K-d = 2, freq[2]=2 → 2 pairs! (4-1-2-5 and 4-1-2-6)
    For d=2 (node 7): K-d = 1, freq[1]=2 → 2 pairs! (7-4-1-2 and 7-4-1-3)
    
  Total at centroid 1: 1 + 2 + 2 + 2 = 7 pairs

STEP 2: Recurse on subtrees {2,5,6,8}, {3}, {4,7}
  (Find more paths of length 3 within each subtree)

Final answer = sum over all centroid levels
```

---

## 8. Applications of Centroid Decomposition

| Problem Type | Approach |
|---|---|
| Count paths of length/weight K | Frequency array at each centroid |
| Closest marked node (updates) | Walk up centroid tree, check ancestors |
| Sum of distances from node to all others | Maintain counts at each centroid ancestor |
| Xor of path values = target | Trie at each centroid level |
| Diameter of tree | Max depth from each centroid |

---

## 9. Centroid Decomposition for Online Queries

Build the centroid tree. For each node, store info at all its centroid ancestors (O(log N) levels).

```
Query: "nearest marked node to v"

For each centroid ancestor c of v (there are O(log N)):
  - We store: minimum distance from c to any marked node in c's component
  - Answer = min over all ancestors c: dist(v, c) + min_dist_from_c_to_marked

Update: "mark node u"
  For each centroid ancestor c of u:
  - Update: min_dist[c] = min(min_dist[c], dist(u, c))
```

---

## 10. Complexity

| | Time | Space |
|---|---|---|
| Build centroid tree | O(N log N) | O(N) |
| Process all paths (one level) | O(N) | O(N) |
| Total (all levels) | O(N log N) | O(N log N) if storing per-level data |
| Depth of centroid tree | O(log N) | — |

---

## 11. Common Mistakes

1. **Forgetting to recompute subtree sizes** — After marking nodes as removed, you MUST recalculate sizes for the current component.

2. **Not cleaning up frequency arrays** — Between subtrees of same centroid, freq must be clean. Between different centroids, same arrays must be reset.

3. **Double-counting paths within same subtree** — The "add one subtree at a time" trick avoids this naturally.

4. **Stack overflow on deep trees** — Use iterative DFS or increase stack size for N > 10^5.

---

## 12. Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  CENTROID DECOMPOSITION vs OTHER TREE TECHNIQUES:               ║
║                                                                  ║
║  "Count/find paths with property X":                            ║
║    → Centroid Decomposition (divide & conquer on paths)         ║
║                                                                  ║
║  "Query on a specific path u→v":                                ║
║    → HLD + Segment Tree                                         ║
║                                                                  ║
║  "Subtree aggregates":                                          ║
║    → Euler Tour + Segment Tree                                  ║
║                                                                  ║
║  "Nearest colored/marked node" (dynamic):                       ║
║    → Centroid Decomposition (online version)                    ║
║                                                                  ║
║  "Update node, query distance to nearest X":                    ║
║    → Centroid Decomposition                                      ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [CF 161D — Distance in Tree](https://codeforces.com/contest/161/problem/D) — Count paths of length K
- [CF 342E — Xenia and Tree](https://codeforces.com/contest/342/problem/E) — Nearest colored node
- [IOI 2011 — Race](https://oj.uz/problem/view/IOI11_race) — Path with K edges, minimize weight
- [CSES — Finding a Centroid](https://cses.fi/problemset/task/2079)

## Related Files
- [Heavy-Light Decomposition](Heavy_Light_Decomposition.md) — Path queries
- [Euler Tour Technique](Euler_Tour_Technique.md) — Subtree queries
