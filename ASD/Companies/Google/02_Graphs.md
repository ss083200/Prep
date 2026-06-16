# Google — Graphs, BFS, DFS, Topological Sort (15 Problems)

---

## Problem 21: Number of Islands (LC #200) ⭐⭐⭐⭐⭐

**Frequency:** Top 5 most asked at Google

### Problem
Given 2D grid of '1' (land) and '0' (water), count number of islands.

### Intuition
> "Scan grid. When you find unvisited land ('1'), that's a NEW island. Flood-fill (DFS/BFS) to mark all connected land as visited. The number of flood-fills triggered = number of islands."

```
╔══════════════════════════════════════════════════════════════╗
║  1 1 0 0 0        After DFS from (0,0): marks all connected ║
║  1 1 0 0 0        Island 1: (0,0),(0,1),(1,0),(1,1)         ║
║  0 0 1 0 0        Island 2: (2,2)                            ║
║  0 0 0 1 1        Island 3: (3,3),(3,4)                      ║
║                                                              ║
║  Answer: 3 islands                                           ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
int numIslands(vector<vector<char>>& grid) {
    int count = 0;
    for (int i = 0; i < grid.size(); i++) {
        for (int j = 0; j < grid[0].size(); j++) {
            if (grid[i][j] == '1') {
                count++;
                dfs(grid, i, j);
            }
        }
    }
    return count;
}

void dfs(vector<vector<char>>& grid, int i, int j) {
    if (i < 0 || i >= grid.size() || j < 0 || j >= grid[0].size() || grid[i][j] != '1') {
        return;
    }
    grid[i][j] = '0';  // Mark visited
    dfs(grid, i + 1, j);
    dfs(grid, i - 1, j);
    dfs(grid, i, j + 1);
    dfs(grid, i, j - 1);
}
```

| Approach | Time | Space |
|----------|------|-------|
| DFS | O(M×N) | O(M×N) stack worst case |
| BFS | O(M×N) | O(min(M,N)) queue |
| DSU | O(M×N × α) | O(M×N) |

**Follow-ups:** 
- Number of Islands II (LC #305): Islands added dynamically → Union-Find
- Max Area of Island (LC #695): Track size during DFS

---

## Problem 22: Course Schedule (LC #207) ⭐⭐⭐⭐⭐

**Frequency:** Very common — cycle detection in directed graph

### Problem
N courses with prerequisites. Can you finish all courses? (Detect cycle in directed graph)

### Intuition
> "Prerequisites form a DAG (Directed Acyclic Graph) if completable. CYCLE = impossible. Two ways to detect: (1) Kahn's BFS (topological sort — if sorted count < total, cycle exists), (2) DFS coloring (white=unvisited, gray=in-progress, black=done — gray→gray = cycle)."

```
╔══════════════════════════════════════════════════════════════╗
║  Kahn's Algorithm (BFS Topological Sort):                    ║
║                                                              ║
║  1. Compute in-degree for all nodes                          ║
║  2. Add all nodes with in-degree 0 to queue                 ║
║  3. Process queue: for each node, reduce neighbors' in-degree║
║     → if neighbor's in-degree becomes 0, add to queue       ║
║  4. If processed count == total nodes → no cycle            ║
║                                                              ║
║  WHY it works: nodes with in-degree 0 have NO dependencies. ║
║  Processing them "removes" their edges, potentially          ║
║  unlocking more nodes. If a cycle exists, nodes IN the       ║
║  cycle NEVER reach in-degree 0 → never processed.           ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
    vector<vector<int>> adj(numCourses);
    vector<int> indegree(numCourses, 0);
    
    for (auto& prereq : prerequisites) {
        adj[prereq[1]].push_back(prereq[0]);
        indegree[prereq[0]]++;
    }
    
    queue<int> ready;
    for (int i = 0; i < numCourses; i++) {
        if (indegree[i] == 0) ready.push(i);
    }
    
    int processedCount = 0;
    while (!ready.empty()) {
        int course = ready.front();
        ready.pop();
        processedCount++;

        for (int dependent : adj[course]) {
            if (--indegree[dependent] == 0) {
                ready.push(dependent);
            }
        }
    }
    return processedCount == numCourses;
}
```

**Follow-up:** Course Schedule II (LC #210): Return the ordering → just collect nodes as you process them.

---

## Problem 23: Word Ladder (LC #127) ⭐⭐⭐⭐⭐

**Frequency:** Top 10 at Google — BFS shortest path

### Problem
Transform beginWord to endWord, changing one letter at a time, each intermediate word in dictionary. Find shortest transformation length.

### Intuition
> "SHORTEST PATH in unweighted graph → BFS. Each word = node. Edge = one letter apart. Key optimization: generate neighbors (26 × word_length possibilities) is faster than checking all pairs O(N² × L)."

```
╔══════════════════════════════════════════════════════════════════╗
║  "hit" → "hot" → "dot" → "dog" → "cog"                        ║
║                                                                  ║
║  BFS guarantees shortest path in unweighted graph.              ║
║  Why not DFS? DFS might find hit→hot→lot→log→cog (longer path) ║
║  before finding the shorter hit→hot→dot→dog→cog.               ║
║                                                                  ║
║  Bidirectional BFS: Start from BOTH ends, meet in middle.       ║
║  Reduces search space from O(26^d) to O(2 × 26^(d/2))          ║
╚══════════════════════════════════════════════════════════════════╝
```

```cpp
int ladderLength(string beginWord, string endWord, vector<string>& wordList) {
    unordered_set<string> wordSet(wordList.begin(), wordList.end());
    if (!wordSet.count(endWord)) return 0;
    
    queue<string> q;
    q.push(beginWord);
    wordSet.erase(beginWord);
    int level = 1;
    
    while (!q.empty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            string word = q.front(); q.pop();
            for (int j = 0; j < word.size(); j++) {
                char orig = word[j];
                for (char c = 'a'; c <= 'z'; c++) {
                    if (c == orig) continue;
                    word[j] = c;
                    if (word == endWord) return level + 1;
                    if (wordSet.count(word)) { q.push(word); wordSet.erase(word); }
                }
                word[j] = orig;
            }
        }
        level++;
    }
    return 0;
}
```

| Time | Space |
|------|-------|
| O(N × L × 26) | O(N × L) |

---

## Problem 24: Alien Dictionary (LC #269) ⭐⭐⭐⭐⭐

**Frequency:** Classic Google problem — topological sort on characters

### Problem
Given sorted list of words in alien language, determine character order.

### Intuition
> "Compare adjacent words → extract edges (ordering rules). Then topological sort. CRITICAL edge case: if shorter word comes after longer prefix (e.g., 'abc' after 'ab'), that's INVALID."

```cpp
string alienOrder(vector<string>& words) {
    unordered_map<char, unordered_set<char>> adj;
    unordered_map<char, int> indegree;
    
    for (auto& w : words) for (char c : w) indegree[c];  // Init all chars
    
    for (int i = 0; i < words.size() - 1; i++) {
        string &w1 = words[i], &w2 = words[i+1];
        int minLen = min(w1.size(), w2.size());
        if (w1.size() > w2.size() && w1.substr(0, minLen) == w2.substr(0, minLen))
            return "";  // Invalid: "abc" before "ab"
        for (int j = 0; j < minLen; j++) {
            if (w1[j] != w2[j]) {
                if (!adj[w1[j]].count(w2[j])) {
                    adj[w1[j]].insert(w2[j]);
                    indegree[w2[j]]++;
                }
                break;
            }
        }
    }
    
    queue<char> q;
    for (auto& [c, deg] : indegree) if (deg == 0) q.push(c);
    string result;
    while (!q.empty()) {
        char c = q.front(); q.pop();
        result += c;
        for (char next : adj[c]) if (--indegree[next] == 0) q.push(next);
    }
    return result.size() == indegree.size() ? result : "";
}
```

---

## Problem 25: Clone Graph (LC #133) ⭐⭐⭐⭐

### Intuition
> "DFS/BFS with a HashMap (original → clone). Before recursing into a neighbor, check if it's already cloned."

```cpp
Node* cloneGraph(Node* node) {
    if (!node) return nullptr;
    unordered_map<Node*, Node*> cloned;
    return dfs(node, cloned);
}

Node* dfs(Node* node, unordered_map<Node*, Node*>& cloned) {
    if (cloned.count(node)) return cloned[node];
    Node* copy = new Node(node->val);
    cloned[node] = copy;
    for (Node* neighbor : node->neighbors)
        copy->neighbors.push_back(dfs(neighbor, cloned));
    return copy;
}
```

---

## Problem 26: Word Search II (LC #212) ⭐⭐⭐⭐

**Frequently asked** — Trie + Backtracking

### Intuition
> "Build Trie from words. DFS on grid, following Trie paths. When you reach end-of-word in Trie, you found a word. Much faster than running Word Search I for each word separately."

```cpp
struct TrieNode {
    TrieNode* children[26] = {};
    string word = "";
};

vector<string> findWords(vector<vector<char>>& board, vector<string>& words) {
    TrieNode* root = new TrieNode();
    for (auto& w : words) {
        TrieNode* node = root;
        for (char c : w) { if (!node->children[c-'a']) node->children[c-'a'] = new TrieNode(); node = node->children[c-'a']; }
        node->word = w;
    }
    
    vector<string> result;
    for (int i = 0; i < board.size(); i++)
        for (int j = 0; j < board[0].size(); j++)
            dfs(board, i, j, root, result);
    return result;
}

void dfs(vector<vector<char>>& board, int i, int j, TrieNode* node, vector<string>& result) {
    if (i<0||i>=board.size()||j<0||j>=board[0].size()||board[i][j]=='#') return;
    char c = board[i][j];
    if (!node->children[c-'a']) return;
    node = node->children[c-'a'];
    if (!node->word.empty()) { result.push_back(node->word); node->word = ""; }
    
    board[i][j] = '#';
    dfs(board,i+1,j,node,result); dfs(board,i-1,j,node,result);
    dfs(board,i,j+1,node,result); dfs(board,i,j-1,node,result);
    board[i][j] = c;
}
```

---

## Problem 27: Network Delay Time (LC #743) ⭐⭐⭐⭐

**Dijkstra's Algorithm**

### Intuition
> "Shortest path from source to ALL nodes → Dijkstra. Return max of all shortest paths (last node to receive signal)."

```cpp
int networkDelayTime(vector<vector<int>>& times, int n, int k) {
    vector<vector<pair<int,int>>> adj(n + 1);
    for (auto& t : times) adj[t[0]].push_back({t[1], t[2]});
    
    vector<int> dist(n + 1, INT_MAX);
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    dist[k] = 0;
    pq.push({0, k});
    
    while (!pq.empty()) {
        auto [d, u] = pq.top(); pq.pop();
        if (d > dist[u]) continue;
        for (auto& [v, w] : adj[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }
    
    int maxDist = *max_element(dist.begin() + 1, dist.end());
    return maxDist == INT_MAX ? -1 : maxDist;
}
```

---

## Problem 28: Accounts Merge (LC #721) ⭐⭐⭐⭐

**Union-Find / DFS on email graph**

### Intuition
> "Each email is a node. Emails belonging to same account are connected. Union-Find or DFS to find connected components. Then group by component."

```cpp
class DSU {
    vector<int> parent, rank_;
public:
    DSU(int n) : parent(n), rank_(n, 0) { iota(parent.begin(), parent.end(), 0); }

    int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);  // path compression
        }
        return parent[x];
    }

    void unite(int x, int y) {
        x = find(x);
        y = find(y);
        if (x == y) return;
        // Union by rank: attach shorter tree under taller tree
        if (rank_[x] < rank_[y]) swap(x, y);
        parent[y] = x;
        if (rank_[x] == rank_[y]) rank_[x]++;
    }
};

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

---

## Problem 29: Detonate Maximum Bombs (LC #2101) ⭐⭐⭐⭐

**Recently asked 2024-2025**

### Intuition
> "DIRECTED graph: bomb A→B if B within A's radius (not necessarily reverse). For each bomb as start, BFS/DFS to count reachable bombs. Max = answer."

```cpp
int maximumDetonation(vector<vector<int>>& bombs) {
    int n = bombs.size();
    vector<vector<int>> adj(n);
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++) {
            if (i == j) continue;
            long long dx = bombs[i][0]-bombs[j][0], dy = bombs[i][1]-bombs[j][1];
            long long r = bombs[i][2];
            if (dx*dx + dy*dy <= r*r) adj[i].push_back(j);
        }
    
    int maxBombs = 0;
    for (int i = 0; i < n; i++) {
        vector<bool> vis(n, false);
        queue<int> q; q.push(i); vis[i] = true;
        int cnt = 0;
        while (!q.empty()) { int u = q.front(); q.pop(); cnt++;
            for (int v : adj[u]) if (!vis[v]) { vis[v] = true; q.push(v); }
        }
        maxBombs = max(maxBombs, cnt);
    }
    return maxBombs;
}
```

---

## Problem 30: Shortest Path in Binary Matrix (LC #1091) ⭐⭐⭐

**BFS on grid — frequently asked**

```cpp
int shortestPathBinaryMatrix(vector<vector<int>>& grid) {
    int n = grid.size();
    if (grid[0][0] || grid[n-1][n-1]) return -1;
    
    queue<pair<int,int>> q;
    q.push({0,0}); grid[0][0] = 1;
    int dirs[8][2] = {{-1,-1},{-1,0},{-1,1},{0,-1},{0,1},{1,-1},{1,0},{1,1}};
    int dist = 1;
    
    while (!q.empty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            auto [r,c] = q.front(); q.pop();
            if (r == n-1 && c == n-1) return dist;
            for (auto& d : dirs) {
                int nr = r+d[0], nc = c+d[1];
                if (nr>=0&&nr<n&&nc>=0&&nc<n&&!grid[nr][nc]) {
                    grid[nr][nc] = 1; q.push({nr,nc});
                }
            }
        }
        dist++;
    }
    return -1;
}
```

---

## Problem 31: Pacific Atlantic Water Flow (LC #417) ⭐⭐⭐

### Intuition
> "Instead of checking from each cell if it can reach both oceans (expensive), do REVERSE: BFS/DFS from ocean borders INWARD. Cell reachable from BOTH oceans = answer."

```cpp
vector<vector<int>> pacificAtlantic(vector<vector<int>>& heights) {
    int m = heights.size(), n = heights[0].size();
    vector<vector<bool>> pacific(m, vector<bool>(n)), atlantic(m, vector<bool>(n));
    
    for (int i = 0; i < m; i++) { dfs(heights, pacific, i, 0); dfs(heights, atlantic, i, n-1); }
    for (int j = 0; j < n; j++) { dfs(heights, pacific, 0, j); dfs(heights, atlantic, m-1, j); }
    
    vector<vector<int>> result;
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (pacific[i][j] && atlantic[i][j]) result.push_back({i, j});
    return result;
}

void dfs(vector<vector<int>>& h, vector<vector<bool>>& vis, int i, int j) {
    vis[i][j] = true;
    int dirs[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
    for (auto& d : dirs) {
        int ni = i+d[0], nj = j+d[1];
        if (ni>=0&&ni<h.size()&&nj>=0&&nj<h[0].size()&&!vis[ni][nj]&&h[ni][nj]>=h[i][j])
            dfs(h, vis, ni, nj);
    }
}
```

---

## Problem 32: Walls and Gates (LC #286) ⭐⭐⭐

### Intuition
> "Multi-source BFS: start BFS from ALL gates simultaneously. Each empty room gets distance from nearest gate."

```cpp
void wallsAndGates(vector<vector<int>>& rooms) {
    int m = rooms.size(), n = rooms[0].size();
    queue<pair<int,int>> q;
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (rooms[i][j] == 0) q.push({i,j});  // All gates
    
    int dirs[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
    while (!q.empty()) {
        auto [r,c] = q.front(); q.pop();
        for (auto& d : dirs) {
            int nr = r+d[0], nc = c+d[1];
            if (nr>=0&&nr<m&&nc>=0&&nc<n&&rooms[nr][nc]==INT_MAX) {
                rooms[nr][nc] = rooms[r][c] + 1;
                q.push({nr,nc});
            }
        }
    }
}
```

---

## Problem 33: Rotting Oranges (LC #994) ⭐⭐⭐

**Multi-source BFS** — same pattern as Walls and Gates.

```cpp
int orangesRotting(vector<vector<int>>& grid) {
    int m = grid.size(), n = grid[0].size(), fresh = 0;
    queue<pair<int,int>> q;
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == 2) q.push({i,j});
            if (grid[i][j] == 1) fresh++;
        }
    if (fresh == 0) return 0;
    
    int dirs[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
    int minutes = 0;
    while (!q.empty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            auto [r,c] = q.front(); q.pop();
            for (auto& d : dirs) {
                int nr=r+d[0], nc=c+d[1];
                if (nr>=0&&nr<m&&nc>=0&&nc<n&&grid[nr][nc]==1) {
                    grid[nr][nc] = 2; fresh--; q.push({nr,nc});
                }
            }
        }
        minutes++;
    }
    return fresh == 0 ? minutes - 1 : -1;
}
```

---

## Problem 34: Graph Valid Tree (LC #261) ⭐⭐⭐

### Intuition
> "A graph is a valid tree iff: (1) edges == n-1, AND (2) it's connected. Check with Union-Find or BFS."

```cpp
bool validTree(int n, vector<vector<int>>& edges) {
    if (edges.size() != n - 1) return false;  // Must have exactly n-1 edges
    
    vector<vector<int>> adj(n);
    for (auto& e : edges) { adj[e[0]].push_back(e[1]); adj[e[1]].push_back(e[0]); }
    
    vector<bool> vis(n, false);
    queue<int> q; q.push(0); vis[0] = true;
    int count = 0;
    while (!q.empty()) { int u = q.front(); q.pop(); count++;
        for (int v : adj[u]) if (!vis[v]) { vis[v] = true; q.push(v); }
    }
    return count == n;  // All nodes reachable
}
```

---

## Problem 35: Minimum Knight Moves (LC #1197) ⭐⭐⭐

**Google specific — BFS with optimization**

```cpp
int minKnightMoves(int x, int y) {
    x = abs(x); y = abs(y);  // Symmetry optimization
    int dirs[8][2] = {{1,2},{2,1},{2,-1},{1,-2},{-1,-2},{-2,-1},{-2,1},{-1,2}};
    
    queue<pair<int,int>> q; q.push({0,0});
    set<pair<int,int>> vis; vis.insert({0,0});
    int steps = 0;
    
    while (!q.empty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            auto [r,c] = q.front(); q.pop();
            if (r == x && c == y) return steps;
            for (auto& d : dirs) {
                int nr = r+d[0], nc = c+d[1];
                if (nr >= -2 && nc >= -2 && !vis.count({nr,nc})) {
                    vis.insert({nr,nc}); q.push({nr,nc});
                }
            }
        }
        steps++;
    }
    return -1;
}
```
