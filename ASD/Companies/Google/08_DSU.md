# Google — Disjoint Set Union / Union-Find (10 Problems)

---

## Core Template: Union-Find with Path Compression + Union by Rank

```cpp
class DSU {
    vector<int> parent, rank_;
public:
    DSU(int n) : parent(n), rank_(n, 0) { iota(parent.begin(), parent.end(), 0); }
    
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);  // Path compression
        return parent[x];
    }
    
    bool unite(int x, int y) {
        x = find(x); y = find(y);
        if (x == y) return false;  // Already connected
        if (rank_[x] < rank_[y]) swap(x, y);
        parent[y] = x;
        if (rank_[x] == rank_[y]) rank_[x]++;
        return true;
    }
    
    bool connected(int x, int y) { return find(x) == find(y); }
};
```

```
╔══════════════════════════════════════════════════════════════════╗
║  WHY Path Compression + Union by Rank?                          ║
║                                                                  ║
║  Without optimization: find() is O(N) worst case (linear chain)║
║  Path compression: every node points directly to root → O(α(N))║
║  Union by rank: smaller tree under larger → balanced            ║
║                                                                  ║
║  α(N) = inverse Ackermann ≈ O(1) for all practical N           ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Problem 1: Accounts Merge (LC #721) ⭐⭐⭐⭐⭐

**Frequency:** Top DSU problem at Google

### Problem
Given list of accounts [name, email1, email2, ...], merge accounts that share any email.

### Intuition
> "Each email is a node. Emails in the same account are connected. Union all emails within an account. Finally, group by root representative."

```cpp
vector<vector<string>> accountsMerge(vector<vector<string>>& accounts) {
    unordered_map<string, int> emailToId;
    unordered_map<string, string> emailToName;
    int id = 0;
    
    for (auto& acc : accounts) {
        for (int i = 1; i < acc.size(); i++) {
            if (!emailToId.count(acc[i])) emailToId[acc[i]] = id++;
            emailToName[acc[i]] = acc[0];
        }
    }
    
    DSU dsu(id);
    for (auto& acc : accounts)
        for (int i = 2; i < acc.size(); i++)
            dsu.unite(emailToId[acc[1]], emailToId[acc[i]]);
    
    unordered_map<int, vector<string>> components;
    for (auto& [email, eid] : emailToId)
        components[dsu.find(eid)].push_back(email);
    
    vector<vector<string>> result;
    for (auto& [root, emails] : components) {
        sort(emails.begin(), emails.end());
        emails.insert(emails.begin(), emailToName[emails[0]]);
        result.push_back(emails);
    }
    return result;
}
```

| Time: O(N × α(N)) | Space: O(N) |

---

## Problem 2: Number of Islands II (LC #305) ⭐⭐⭐⭐⭐

**Google favorite** — dynamic connectivity

### Problem
Initially empty grid. Islands appear one by one at given positions. After each addition, return number of islands.

### Intuition
> "Each new land cell starts as its own island. Check 4 neighbors — if any is land, union them. Track component count: +1 for new cell, -1 for each successful union."

```cpp
vector<int> numIslands2(int m, int n, vector<vector<int>>& positions) {
    DSU dsu(m * n);
    vector<vector<bool>> grid(m, vector<bool>(n, false));
    int count = 0;
    vector<int> result;
    int dirs[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
    
    for (auto& pos : positions) {
        int r = pos[0], c = pos[1];
        if (grid[r][c]) { result.push_back(count); continue; }
        grid[r][c] = true;
        count++;
        
        for (auto& d : dirs) {
            int nr = r+d[0], nc = c+d[1];
            if (nr>=0 && nr<m && nc>=0 && nc<n && grid[nr][nc]) {
                if (dsu.unite(r*n+c, nr*n+nc)) count--;
            }
        }
        result.push_back(count);
    }
    return result;
}
```

**Follow-up:** What if islands can also disappear? → Offline processing with time reversal.

---

## Problem 3: Redundant Connection (LC #684) ⭐⭐⭐⭐

### Problem
Find the edge that, if removed, makes the graph a tree (exactly n-1 edges, connected, no cycle).

### Intuition
> "Process edges in order. The FIRST edge where both endpoints already share the same root = creates cycle = redundant."

```cpp
vector<int> findRedundantConnection(vector<vector<int>>& edges) {
    int n = edges.size();
    DSU dsu(n + 1);
    for (auto& e : edges)
        if (!dsu.unite(e[0], e[1])) return e;
    return {};
}
```

| Time: O(N × α(N)) | Space: O(N) |

---

## Problem 4: Smallest String With Swaps (LC #1202) ⭐⭐⭐⭐

### Intuition
> "If indices (i,j) can be swapped, they're in the same component. Within a component, you can sort characters freely (transitive swaps). So: union indices, group chars by component, sort each group, place back."

```cpp
string smallestStringWithSwaps(string s, vector<vector<int>>& pairs) {
    int n = s.size();
    DSU dsu(n);
    for (auto& p : pairs) dsu.unite(p[0], p[1]);
    
    unordered_map<int, vector<int>> components;
    for (int i = 0; i < n; i++) components[dsu.find(i)].push_back(i);
    
    for (auto& [root, indices] : components) {
        string chars;
        for (int idx : indices) chars += s[idx];
        sort(chars.begin(), chars.end());
        for (int i = 0; i < indices.size(); i++) s[indices[i]] = chars[i];
    }
    return s;
}
```

---

## Problem 5: Satisfiability of Equality Equations (LC #990) ⭐⭐⭐⭐

### Intuition
> "Process '==' first: union the variables. Then check '!=': if both share same root, CONTRADICTION."

```cpp
bool equationsPossible(vector<string>& equations) {
    DSU dsu(26);
    for (auto& eq : equations)
        if (eq[1] == '=') dsu.unite(eq[0]-'a', eq[3]-'a');
    for (auto& eq : equations)
        if (eq[1] == '!' && dsu.connected(eq[0]-'a', eq[3]-'a')) return false;
    return true;
}
```

---

## Problem 6: Longest Consecutive Sequence (LC #128) — DSU approach ⭐⭐⭐⭐

### Intuition
> "For each number, if (num+1) exists, union them. Track component sizes. Max size = answer."

```cpp
int longestConsecutive(vector<int>& nums) {
    unordered_map<int, int> numToIdx;
    int n = nums.size();
    if (n == 0) return 0;
    
    DSU dsu(n);
    vector<int> size(n, 1);
    
    for (int i = 0; i < n; i++) {
        if (numToIdx.count(nums[i])) continue;
        numToIdx[nums[i]] = i;
        if (numToIdx.count(nums[i] - 1)) {
            int root1 = dsu.find(i), root2 = dsu.find(numToIdx[nums[i]-1]);
            if (root1 != root2) { dsu.unite(root1, root2); size[dsu.find(root1)] = size[root1]+size[root2]; }
        }
        if (numToIdx.count(nums[i] + 1)) {
            int root1 = dsu.find(i), root2 = dsu.find(numToIdx[nums[i]+1]);
            if (root1 != root2) { dsu.unite(root1, root2); size[dsu.find(root1)] = size[root1]+size[root2]; }
        }
    }
    return *max_element(size.begin(), size.end());
}
```

---

## Problem 7: Most Stones Removed with Same Row or Column (LC #947) ⭐⭐⭐⭐

### Intuition
> "Two stones in same row OR column are connected. Connected component of size k → can remove (k-1) stones. Answer = total stones - number of components."

```cpp
int removeStones(vector<vector<int>>& stones) {
    int n = stones.size();
    DSU dsu(n);
    
    unordered_map<int, int> rowFirst, colFirst;
    for (int i = 0; i < n; i++) {
        int r = stones[i][0], c = stones[i][1];
        if (rowFirst.count(r)) dsu.unite(i, rowFirst[r]);
        else rowFirst[r] = i;
        if (colFirst.count(c)) dsu.unite(i, colFirst[c]);
        else colFirst[c] = i;
    }
    
    unordered_set<int> components;
    for (int i = 0; i < n; i++) components.insert(dsu.find(i));
    return n - components.size();
}
```

---

## Problem 8: Number of Connected Components (LC #323) ⭐⭐⭐

```cpp
int countComponents(int n, vector<vector<int>>& edges) {
    DSU dsu(n);
    int components = n;
    for (auto& e : edges)
        if (dsu.unite(e[0], e[1])) components--;
    return components;
}
```

---

## Problem 9: Earliest Moment When Everyone Becomes Friends (LC #1101) ⭐⭐⭐

### Intuition
> "Sort by timestamp. Process friendships chronologically. When component count reaches 1, everyone is connected."

```cpp
int earliestAcq(vector<vector<int>>& logs, int n) {
    sort(logs.begin(), logs.end());
    DSU dsu(n);
    int components = n;
    for (auto& log : logs) {
        if (dsu.unite(log[1], log[2])) components--;
        if (components == 1) return log[0];
    }
    return -1;
}
```

---

## Problem 10: Making A Large Island (LC #827) ⭐⭐⭐⭐⭐

**Hard — frequently asked at Google**

### Intuition
> "Step 1: DSU to find all island components and their sizes. Step 2: For each '0' cell, check all 4 neighbors — sum UNIQUE neighboring component sizes + 1. Track max."

```cpp
int largestIsland(vector<vector<int>>& grid) {
    int n = grid.size();
    DSU dsu(n * n);
    vector<int> sz(n * n, 1);
    int dirs[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
    
    // Step 1: Build components
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (grid[i][j] == 1)
                for (auto& d : dirs) {
                    int ni = i+d[0], nj = j+d[1];
                    if (ni>=0&&ni<n&&nj>=0&&nj<n&&grid[ni][nj]==1) {
                        int r1 = dsu.find(i*n+j), r2 = dsu.find(ni*n+nj);
                        if (r1 != r2) { int s = sz[r1]+sz[r2]; dsu.unite(r1,r2); sz[dsu.find(r1)] = s; }
                    }
                }
    
    // Step 2: Try flipping each 0
    int maxIsland = 0;
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == 1) { maxIsland = max(maxIsland, sz[dsu.find(i*n+j)]); continue; }
            unordered_set<int> seen;
            int total = 1;
            for (auto& d : dirs) {
                int ni = i+d[0], nj = j+d[1];
                if (ni>=0&&ni<n&&nj>=0&&nj<n&&grid[ni][nj]==1) {
                    int root = dsu.find(ni*n+nj);
                    if (!seen.count(root)) { total += sz[root]; seen.insert(root); }
                }
            }
            maxIsland = max(maxIsland, total);
        }
    return maxIsland == 0 ? 1 : maxIsland;
}
```

---

## 🧠 When to Use DSU vs BFS/DFS

| Scenario | Use DSU | Use BFS/DFS |
|----------|---------|-------------|
| Dynamic connectivity (edges added over time) | ✅ | ❌ |
| Static graph components | Either works | ✅ simpler |
| Need shortest path | ❌ | ✅ |
| Cycle detection (undirected) | ✅ | ✅ |
| Kruskal's MST | ✅ | ❌ |
| Query "are X and Y connected?" repeatedly | ✅ O(α(N)) | ❌ O(N) each |
