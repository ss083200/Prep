# Problem 7: Distance Queries in Tree (Centroid Decomposition)

## Problem Statement
Given a weighted tree with N nodes, answer Q queries: "How many paths of length exactly K exist that pass through or start/end at node v?"

**Variant (simpler):** Given a tree, answer Q queries of the form: "How many pairs (u, w) have dist(u, w) = K?"

**Constraints:** N ≤ 10⁵, K ≤ 10⁶

---

## Why Centroid Decomposition?
Counting paths of a specific length in a tree is hard with brute force O(N²). Centroid decomposition lets us:
- Process paths that pass through a centroid in O(N) per level
- Since centroid tree has O(log N) depth, total is O(N log N)

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  CENTROID DECOMPOSITION FOR PATH COUNTING:                      ║
║                                                                  ║
║  1. Find centroid C of the tree                                 ║
║  2. For all paths passing through C:                            ║
║     - Compute dist(C, u) for all u in subtree                 ║
║     - Count pairs where dist(C,u) + dist(C,v) = K             ║
║       (u and v in DIFFERENT subtrees of C)                     ║
║  3. Remove C, recurse on each remaining subtree                ║
║                                                                  ║
║  Key: "Different subtrees" avoids double-counting.             ║
║  Trick: count ALL pairs with sum=K, then SUBTRACT pairs from   ║
║  same subtree.                                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Tree (edge weights all = 1):
        1
       /|\
      2  3  4
     / \    |
    5   6   7
   /
  8

Find centroid: size=8, centroid=1 or 2 (let's say 2, size balanced)
Actually with N=8, centroid is node 2 (removing it: max component ≤ 4)

Processing centroid C=2:
  Distances from C=2:
    2→1: 1     2→5: 1     2→6: 1
    1→3: 2     5→8: 2
    1→4: 2
    4→7: 3

  Distances: [0, 1, 1, 1, 2, 2, 2, 3]  (C itself is distance 0)
  
  For K=3: count pairs (u,v) with dist[u]+dist[v]=3
    (dist=1, dist=2): nodes at dist 1: {1,5,6}, at dist 2: {3,4,8}
    Pairs: 3×3 = 9... but must subtract same-subtree pairs!
    
  Subtrees of C=2: {1,3,4,7} and {5,8} and {6}
    Subtree {1,3,4,7}: dists from C: 1,2,2,3
      Same-subtree pairs with sum=3: (dist1=1,dist2=2): 1×2=2 pairs
    Subtree {5,8}: dists: 1,2
      Same-subtree pairs with sum=3: (1,2): 1×1=1 pair
    Subtree {6}: dists: 1
      No pairs
    
  Answer for C: 9 - 2 - 1 = 6 valid pairs through C with dist=3
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 100005;
vector<pair<int,int>> adj[MAXN];  // {neighbor, weight}
bool removed[MAXN];
int subtreeSize[MAXN];
int n;
long long answer = 0;  // count of pairs with distance = K
int K;

// Compute subtree sizes
int computeSize(int u, int p) {
    subtreeSize[u] = 1;
    for (auto [v, w] : adj[u]) {
        if (v == p || removed[v]) continue;
        subtreeSize[u] += computeSize(v, u);
    }
    return subtreeSize[u];
}

// Find centroid
int findCentroid(int u, int p, int treeSize) {
    for (auto [v, w] : adj[u]) {
        if (v == p || removed[v]) continue;
        if (subtreeSize[v] > treeSize / 2)
            return findCentroid(v, u, treeSize);
    }
    return u;
}

// Collect all distances from centroid to nodes in its component
vector<int> distances;
void collectDistances(int u, int p, int dist) {
    distances.push_back(dist);
    for (auto [v, w] : adj[u]) {
        if (v == p || removed[v]) continue;
        collectDistances(v, u, dist + w);
    }
}

// Count pairs with sum = K using a frequency array
long long countPairs(vector<int>& dists, int target) {
    vector<int> freq(target + 1, 0);
    long long count = 0;
    
    for (int d : dists) {
        if (d > target) continue;
        // How many existing distances pair with d to make target?
        count += freq[target - d];
        freq[d]++;
    }
    return count;
}

// Main centroid decomposition
void solve(int u) {
    int sz = computeSize(u, -1);
    int centroid = findCentroid(u, -1, sz);
    removed[centroid] = true;
    
    // Collect all distances from centroid (including centroid itself at dist 0)
    vector<int> allDists;
    allDists.push_back(0);  // centroid itself
    
    // For each subtree, count pairs and subtract same-subtree pairs
    for (auto [v, w] : adj[centroid]) {
        if (removed[v]) continue;
        
        distances.clear();
        collectDistances(v, centroid, w);
        
        // Subtract: pairs within this subtree that sum to K
        // (these would be incorrectly counted as "through centroid")
        // Actually, better approach: add distances incrementally
        
        // Add these distances to allDists for later
        for (int d : distances) allDists.push_back(d);
    }
    
    // Count ALL pairs from allDists with sum = K
    answer += countPairs(allDists, K);
    
    // But we need to subtract same-subtree pairs!
    // Better approach: process subtrees one by one, accumulating
    // Let me rewrite with the standard technique:
    
    // RESET and use the "add subtrees one by one" approach
    answer = 0;  // (simplified — see clean version below)
    
    // Recurse on remaining subtrees
    for (auto [v, w] : adj[centroid]) {
        if (removed[v]) continue;
        solve(v);
    }
}

// CLEAN VERSION: Standard centroid decomposition for counting paths of length K
namespace Clean {
    vector<int> freq;  // freq[d] = number of nodes at distance d from centroid (processed so far)
    long long ans = 0;
    
    void getDists(int u, int p, int d, vector<int>& dists) {
        if (d > K) return;  // prune
        dists.push_back(d);
        for (auto [v, w] : adj[u]) {
            if (v == p || removed[v]) continue;
            getDists(v, u, d + w, dists);
        }
    }
    
    void solve(int u) {
        int sz = computeSize(u, -1);
        int centroid = findCentroid(u, -1, sz);
        removed[centroid] = true;
        
        // freq[0] = 1 (centroid itself at distance 0)
        vector<int> toReset;
        freq[0] = 1;
        toReset.push_back(0);
        
        for (auto [v, w] : adj[centroid]) {
            if (removed[v]) continue;
            
            vector<int> dists;
            getDists(v, centroid, w, dists);
            
            // Count pairs: new distances paired with already-processed distances
            for (int d : dists) {
                if (K - d >= 0 && K - d < (int)freq.size())
                    ans += freq[K - d];
            }
            
            // Add these distances to freq for future subtrees
            for (int d : dists) {
                if (d < (int)freq.size()) {
                    freq[d]++;
                    toReset.push_back(d);
                }
            }
        }
        
        // Reset freq (don't use memset on entire array — too slow)
        for (int d : toReset) freq[d] = 0;
        
        // Recurse
        for (auto [v, w] : adj[centroid]) {
            if (removed[v]) continue;
            solve(v);
        }
    }
    
    void run() {
        freq.assign(K + 1, 0);
        memset(removed, false, sizeof(removed));
        solve(1);
        cout << ans << "\n";
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    cin >> n >> K;
    for (int i = 0; i < n - 1; i++) {
        int u, v, w;
        cin >> u >> v >> w;
        adj[u].push_back({v, w});
        adj[v].push_back({u, w});
    }
    
    Clean::run();
    return 0;
}
```

---

## Complexity
| Operation | Time |
|-----------|------|
| Centroid decomposition | O(N log N) |
| Collecting distances per level | O(N) |
| Counting pairs per level | O(N) |
| **Total** | **O(N log N)** |

Space: O(N + K) for frequency array

---

## Key Takeaways
- Process subtrees of centroid **one by one** to avoid same-subtree counting
- After processing a subtree's distances: count pairs with already-seen distances, then add to freq
- Reset freq using a "toReset" list (not memset on full array — would be O(K) per centroid)
- Prune: skip distances > K immediately
- Centroid decomposition depth is O(log N), so total work is O(N log N)

## Related
- [Centroid Decomposition Concept](../Concepts/Centroid_Decomposition.md)
- [Problem 6: Path Queries (HLD)](06_Path_Queries_Tree.md)
