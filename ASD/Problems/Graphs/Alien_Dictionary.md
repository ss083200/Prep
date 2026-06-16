# Alien Dictionary — LC #269

**Pattern:** Topological Sort  
**Difficulty:** Hard  
**Companies:** Google, Amazon, Meta  
**Link:** [LeetCode #269](https://leetcode.com/problems/alien-dictionary/)

---

## Problem Statement

Given a sorted list of words in an alien language, derive the order of characters in that language. Return the characters in sorted order. If invalid (cycle), return `""`. If multiple valid orderings, return any.

### Examples

```
Input:  words = ["wrt","wrf","er","ett","rftt"]
Output: "wertf"
Explanation:
  "wrt" < "wrf" → t comes before f
  "wrt" < "er"  → w comes before e
  "er" < "ett"  → r comes before t
  "ett" < "rftt" → e comes before r
  Order: w → e → r → t → f
```

### Constraints
- `1 <= words.length <= 100`
- `1 <= words[i].length <= 100`
- All characters are lowercase English letters

---

## Intuition

> **🔑 Hook: "Compare adjacent words to extract ordering rules (edges). Then topological sort those edges. Invalid = cycle or longer word before shorter prefix."**

```
╔═══════════════════════════════════════════════════════════════════╗
║  EXTRACTING EDGES FROM SORTED ORDER                               ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  Compare consecutive pairs — first differing char gives an edge  ║
║                                                                   ║
║  "wrt" vs "wrf" → first diff at pos 2: t → f                   ║
║  "wrf" vs "er"  → first diff at pos 0: w → e                   ║
║  "er"  vs "ett" → first diff at pos 1: r → t                   ║
║  "ett" vs "rftt"→ first diff at pos 0: e → r                   ║
║                                                                   ║
║  Graph: t→f, w→e, r→t, e→r                                     ║
║  Topo sort: w → e → r → t → f  ✓                               ║
║                                                                   ║
║  INVALID CASE: ["abc", "ab"] → longer word before prefix → ""   ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Optimal — Build Graph + Topological Sort

```cpp
string alienOrder(vector<string>& words) {
    // Step 1: Initialize in-degree for all characters that appear
    unordered_map<char, int> indegree;
    unordered_map<char, unordered_set<char>> adj;
    
    for (auto& w : words)
        for (char c : w)
            indegree[c];  // Initialize with 0
    
    // Step 2: Extract edges from consecutive word pairs
    for (int i = 0; i < words.size() - 1; i++) {
        string& w1 = words[i], &w2 = words[i+1];
        int minLen = min(w1.size(), w2.size());
        
        // Invalid: longer word is prefix of shorter
        if (w1.size() > w2.size() && w1.substr(0, minLen) == w2.substr(0, minLen))
            return "";
        
        // Find first differing character
        for (int j = 0; j < minLen; j++) {
            if (w1[j] != w2[j]) {
                if (!adj[w1[j]].count(w2[j])) {
                    adj[w1[j]].insert(w2[j]);
                    indegree[w2[j]]++;
                }
                break;  // Only first difference matters!
            }
        }
    }
    
    // Step 3: Kahn's topological sort
    queue<char> q;
    for (auto& [c, deg] : indegree)
        if (deg == 0) q.push(c);
    
    string result;
    while (!q.empty()) {
        char c = q.front(); q.pop();
        result += c;
        for (char next : adj[c])
            if (--indegree[next] == 0) q.push(next);
    }
    
    // If not all chars processed → cycle
    return result.size() == indegree.size() ? result : "";
}
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| Topo Sort | O(C) | O(1) or O(U + min(U², N)) |

Where C = total chars in all words, U = unique chars (≤26), N = number of words.

---

## Similar Problems
- [Course Schedule II (LC #210)](https://leetcode.com/problems/course-schedule-ii/)
- [Sequence Reconstruction (LC #444)](https://leetcode.com/problems/sequence-reconstruction/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)
