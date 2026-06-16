# Clone Graph — LC #133

**Pattern:** BFS/DFS + HashMap  
**Difficulty:** Medium  
**Companies:** Meta, Amazon, Microsoft  
**Link:** [LeetCode #133](https://leetcode.com/problems/clone-graph/)

---

## Problem Statement

Given a reference of a node in a connected undirected graph, return a **deep copy** (clone) of the graph. Each node has a value and a list of neighbors.

### Examples

```
Input:  adjList = [[2,4],[1,3],[2,4],[1,3]]
Output: [[2,4],[1,3],[2,4],[1,3]]  (deep copy)
```

```
1 ── 2
│    │
4 ── 3
```

### Constraints
- Number of nodes: [0, 100]
- `1 <= Node.val <= 100`
- No duplicate edges, no self-loops
- Graph is connected

---

## Intuition

> **🔑 Hook: "HashMap maps original node → cloned node. DFS/BFS: if already cloned, return clone; else create clone and recurse on neighbors."**

The challenge: nodes reference each other (cycles possible). We need to:
1. Create a new node for each original node
2. Wire up the same neighbor relationships
3. Not duplicate nodes (use a map to track what's already cloned)

```
╔═══════════════════════════════════════════════════════════════╗
║  CLONE WITH HASHMAP                                           ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Original:        Clone:                                     ║
║  1 ── 2           1' ── 2'                                   ║
║  │    │           │     │                                    ║
║  4 ── 3           4' ── 3'                                   ║
║                                                               ║
║  HashMap: {1→1', 2→2', 3→3', 4→4'}                         ║
║                                                               ║
║  DFS from node 1:                                            ║
║    Create 1'. Map[1]=1'                                      ║
║    Neighbor 2: not in map → create 2'. Map[2]=2'             ║
║      Neighbor 1: IN MAP → use 1'. Add to 2'.neighbors       ║
║      Neighbor 3: not in map → create 3'. Map[3]=3'           ║
║        ...                                                    ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — DFS (Recursive)

```cpp
class Solution {
    unordered_map<Node*, Node*> cloned;  // original → clone
    
public:
    Node* cloneGraph(Node* node) {
        if (!node) return nullptr;
        
        // Already cloned? Return the clone
        if (cloned.count(node)) return cloned[node];
        
        // Create clone (without neighbors initially)
        Node* clone = new Node(node->val);
        cloned[node] = clone;
        
        // Clone all neighbors recursively
        for (Node* neighbor : node->neighbors) {
            clone->neighbors.push_back(cloneGraph(neighbor));
        }
        
        return clone;
    }
};
```

## Approach 2 — BFS

```cpp
Node* cloneGraph(Node* node) {
    if (!node) return nullptr;
    
    unordered_map<Node*, Node*> cloned;
    queue<Node*> q;
    
    cloned[node] = new Node(node->val);
    q.push(node);
    
    while (!q.empty()) {
        Node* curr = q.front(); q.pop();
        
        for (Node* neighbor : curr->neighbors) {
            if (!cloned.count(neighbor)) {
                cloned[neighbor] = new Node(neighbor->val);
                q.push(neighbor);
            }
            cloned[curr]->neighbors.push_back(cloned[neighbor]);
        }
    }
    
    return cloned[node];
}
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DFS | O(V + E) | O(V) | HashMap + recursion stack |
| BFS | O(V + E) | O(V) | HashMap + queue |

---

## Similar Problems
- [Copy List with Random Pointer (LC #138)](https://leetcode.com/problems/copy-list-with-random-pointer/)
- [Clone Binary Tree With Random Pointer (LC #1485)](https://leetcode.com/problems/clone-binary-tree-with-random-pointer/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)
