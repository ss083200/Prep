# Course Schedule I & II — LC #207 / #210

**Pattern:** Topological Sort (BFS — Kahn's Algorithm)  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Meta, Microsoft  
**Link:** [LC #207](https://leetcode.com/problems/course-schedule/) / [LC #210](https://leetcode.com/problems/course-schedule-ii/)

---

## Problem Statement

### Course Schedule I (LC #207)
There are `numCourses` courses labeled `0` to `numCourses - 1`. You are given `prerequisites` where `prerequisites[i] = [ai, bi]` means you must take course `bi` before course `ai`. Return `true` if you can finish all courses (i.e., no cycle in the prerequisite graph).

### Course Schedule II (LC #210)
Same setup but return a valid ordering of courses. If impossible, return empty array.

### Examples

**Example 1 (LC 207):**
```
Input:  numCourses = 2, prerequisites = [[1,0]]
Output: true
Explanation: Take course 0, then course 1.
```

**Example 2 (LC 207):**
```
Input:  numCourses = 2, prerequisites = [[1,0],[0,1]]
Output: false
Explanation: Cycle! 0→1→0
```

**Example 3 (LC 210):**
```
Input:  numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]
Output: [0,1,2,3] or [0,2,1,3]
```

### Constraints
- `1 <= numCourses <= 2000`
- `0 <= prerequisites.length <= 5000`
- All pairs are unique

---

## Intuition

> **🔑 Hook: "Topological sort = process courses with 0 prerequisites first, then remove them and repeat. If all processed → no cycle."**

This is **cycle detection in a directed graph** disguised as a scheduling problem. If there's a cycle, it's impossible to complete all courses.

**Kahn's Algorithm (BFS-based Topological Sort):**
1. Count in-degrees (number of prerequisites)
2. Add all courses with in-degree 0 to queue (no prerequisites!)
3. Process: take course, reduce in-degree of dependent courses
4. Repeat until queue empty
5. If processed count = numCourses → valid (no cycle)

```
╔═══════════════════════════════════════════════════════════════════╗
║  KAHN'S ALGORITHM VISUAL                                          ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  Prerequisites: [[1,0],[2,0],[3,1],[3,2]]                        ║
║                                                                   ║
║  Graph:    0 → 1 → 3                                            ║
║            0 → 2 → 3                                            ║
║                                                                   ║
║  In-degrees: [0:0, 1:1, 2:1, 3:2]                               ║
║                                                                   ║
║  Step 1: Queue = [0] (in-degree 0)                               ║
║                                                                   ║
║  Step 2: Process 0 → reduce in-degree of 1,2                    ║
║    In-degrees: [1:0, 2:0, 3:2]                                   ║
║    Queue = [1, 2]   Order: [0]                                   ║
║                                                                   ║
║  Step 3: Process 1 → reduce in-degree of 3                      ║
║    In-degrees: [2:0, 3:1]                                        ║
║    Queue = [2]   Order: [0, 1]                                   ║
║                                                                   ║
║  Step 4: Process 2 → reduce in-degree of 3                      ║
║    In-degrees: [3:0]                                             ║
║    Queue = [3]   Order: [0, 1, 2]                                ║
║                                                                   ║
║  Step 5: Process 3 → no neighbors                                ║
║    Queue = []   Order: [0, 1, 2, 3]                              ║
║                                                                   ║
║  Processed 4 == numCourses 4 → Valid! ✓                          ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Course Schedule I — Can Finish?

```cpp
bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
    vector<vector<int>> adj(numCourses);  // Adjacency list
    vector<int> indegree(numCourses, 0);  // In-degree count
    
    // Build graph
    for (auto& p : prerequisites) {
        adj[p[1]].push_back(p[0]);  // p[1] → p[0] (take p[1] before p[0])
        indegree[p[0]]++;
    }
    
    // Start with all courses having 0 prerequisites
    queue<int> q;
    for (int i = 0; i < numCourses; i++) {
        if (indegree[i] == 0) q.push(i);
    }
    
    int processed = 0;
    while (!q.empty()) {
        int course = q.front(); q.pop();
        processed++;
        
        // "Take" this course → reduce in-degree of dependent courses
        for (int next : adj[course]) {
            indegree[next]--;
            if (indegree[next] == 0) q.push(next);  // Ready to take!
        }
    }
    
    return processed == numCourses;  // All courses processed → no cycle
}
```

## Course Schedule II — Return Ordering

```cpp
vector<int> findOrder(int numCourses, vector<vector<int>>& prerequisites) {
    vector<vector<int>> adj(numCourses);
    vector<int> indegree(numCourses, 0);
    
    for (auto& p : prerequisites) {
        adj[p[1]].push_back(p[0]);
        indegree[p[0]]++;
    }
    
    queue<int> q;
    for (int i = 0; i < numCourses; i++) {
        if (indegree[i] == 0) q.push(i);
    }
    
    vector<int> order;
    while (!q.empty()) {
        int course = q.front(); q.pop();
        order.push_back(course);
        
        for (int next : adj[course]) {
            if (--indegree[next] == 0) q.push(next);
        }
    }
    
    return order.size() == numCourses ? order : vector<int>{};
}
```

## DFS-based Topological Sort (Alternative)

```cpp
class Solution {
    enum State { UNVISITED, IN_PROGRESS, DONE };
    
    bool dfs(int node, vector<vector<int>>& adj, vector<State>& state, vector<int>& order) {
        state[node] = IN_PROGRESS;
        
        for (int next : adj[node]) {
            if (state[next] == IN_PROGRESS) return false;  // Cycle detected!
            if (state[next] == UNVISITED) {
                if (!dfs(next, adj, state, order)) return false;
            }
        }
        
        state[node] = DONE;
        order.push_back(node);  // Post-order → reverse gives topo order
        return true;
    }
    
public:
    vector<int> findOrder(int numCourses, vector<vector<int>>& prerequisites) {
        vector<vector<int>> adj(numCourses);
        for (auto& p : prerequisites) adj[p[1]].push_back(p[0]);
        
        vector<State> state(numCourses, UNVISITED);
        vector<int> order;
        
        for (int i = 0; i < numCourses; i++) {
            if (state[i] == UNVISITED) {
                if (!dfs(i, adj, state, order)) return {};
            }
        }
        
        reverse(order.begin(), order.end());
        return order;
    }
};
```

---

## Cycle Detection Insight

```
╔═══════════════════════════════════════════════════════════════╗
║  WHY CYCLE = IMPOSSIBLE                                       ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  If A → B → C → A (cycle):                                  ║
║    - A needs B first                                         ║
║    - B needs C first                                         ║
║    - C needs A first → deadlock!                             ║
║                                                               ║
║  In Kahn's: nodes in cycle never reach in-degree 0           ║
║  → processed < numCourses → return false                    ║
║                                                               ║
║  In DFS: hitting IN_PROGRESS node = back edge = cycle        ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| BFS (Kahn's) | O(V + E) | O(V + E) | V=courses, E=prerequisites |
| DFS | O(V + E) | O(V + E) | Same asymptotically |

---

## Similar Problems
- [Alien Dictionary (LC #269)](https://leetcode.com/problems/alien-dictionary/) — Topological Sort
- [Parallel Courses (LC #1136)](https://leetcode.com/problems/parallel-courses/)
- [Course Schedule III (LC #630)](https://leetcode.com/problems/course-schedule-iii/) — Greedy, not topo sort

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)
