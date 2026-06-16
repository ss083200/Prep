# Remove Invalid Parentheses — LC #301

**Pattern:** BFS / Backtracking  
**Difficulty:** Hard  
**Companies:** Meta, Google, Amazon  
**Link:** [LeetCode #301](https://leetcode.com/problems/remove-invalid-parentheses/)

---

## Problem Statement

Given a string `s` that contains parentheses and letters, remove the **minimum number** of invalid parentheses to make the input string valid. Return all possible results (no duplicates).

### Examples

**Example 1:**
```
Input:  s = "()())()"
Output: ["(())()", "()()()" ]
```

**Example 2:**
```
Input:  s = "(a)())()"
Output: ["(a())()", "(a)()()" ]
```

**Example 3:**
```
Input:  s = ")("
Output: [""]
```

### Constraints
- `1 <= s.length <= 25`
- `s` consists of lowercase English letters and parentheses.
- At most 20 parentheses in `s`.

---

## Intuition

> **🔑 Hook: "BFS level-by-level: try removing one bracket at a time. First level that produces valid strings = minimum removals."**

**BFS Approach:** Explore all strings reachable by removing exactly 1 bracket. If any are valid, return them. Otherwise, remove one more from each and repeat. BFS guarantees minimum removals.

**Optimized Backtracking:** First count how many `(` and `)` must be removed, then backtrack to find all valid combinations.

```
╔═══════════════════════════════════════════════════════════════════╗
║  BFS LEVEL-BY-LEVEL                                               ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  s = "()())()"                                                   ║
║                                                                   ║
║  Level 0: {"()())()"} → not valid                                ║
║                                                                   ║
║  Level 1: try removing each bracket position                     ║
║    Remove idx 0: ")())()"  → not valid                           ║
║    Remove idx 1: "(())()"  → VALID ✓                             ║
║    Remove idx 2: "()()()"  → VALID ✓                             ║
║    Remove idx 3: "()()()"  → duplicate                           ║
║    Remove idx 4: "()()()"  → duplicate                           ║
║    Remove idx 5: "()()()"  → duplicate                           ║
║    ...                                                            ║
║                                                                   ║
║  Found valid at level 1 → return ["(())()", "()()()"]           ║
║  (Minimum removals = 1)                                          ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — BFS (Simple & Clear)

```cpp
vector<string> removeInvalidParentheses(string s) {
    vector<string> result;
    unordered_set<string> visited;
    queue<string> q;
    
    q.push(s);
    visited.insert(s);
    bool found = false;
    
    while (!q.empty()) {
        int size = q.size();
        
        for (int i = 0; i < size; i++) {
            string curr = q.front(); q.pop();
            
            if (isValid(curr)) {
                result.push_back(curr);
                found = true;  // Found at this level = minimum removals
            }
            
            if (found) continue;  // Don't go deeper once we found valid strings
            
            // Try removing each character
            for (int j = 0; j < curr.size(); j++) {
                if (curr[j] != '(' && curr[j] != ')') continue;  // Skip letters
                
                string next = curr.substr(0, j) + curr.substr(j + 1);
                if (visited.find(next) == visited.end()) {
                    visited.insert(next);
                    q.push(next);
                }
            }
        }
        
        if (found) break;  // All valid results found at this level
    }
    
    return result;
}

bool isValid(const string& s) {
    int count = 0;
    for (char c : s) {
        if (c == '(') count++;
        else if (c == ')') count--;
        if (count < 0) return false;  // More ')' than '(' at any point
    }
    return count == 0;
}
```

## Approach 2 — Optimized Backtracking

```cpp
class Solution {
    vector<string> result;
public:
    vector<string> removeInvalidParentheses(string s) {
        // Count minimum removals needed
        int remL = 0, remR = 0;
        for (char c : s) {
            if (c == '(') remL++;
            else if (c == ')') {
                if (remL > 0) remL--;  // Matched with a '('
                else remR++;            // Unmatched ')'
            }
        }
        
        backtrack(s, 0, remL, remR);
        return result;
    }
    
    void backtrack(string s, int start, int remL, int remR) {
        if (remL == 0 && remR == 0) {
            if (isValid(s)) result.push_back(s);
            return;
        }
        
        for (int i = start; i < s.size(); i++) {
            // Skip duplicates: if same char as previous, skip to avoid duplicate results
            if (i > start && s[i] == s[i-1]) continue;
            
            // Try removing '(' if we still need to remove some
            if (s[i] == '(' && remL > 0) {
                backtrack(s.substr(0, i) + s.substr(i+1), i, remL-1, remR);
            }
            // Try removing ')' if we still need to remove some
            if (s[i] == ')' && remR > 0) {
                backtrack(s.substr(0, i) + s.substr(i+1), i, remL, remR-1);
            }
        }
    }
    
    bool isValid(const string& s) {
        int count = 0;
        for (char c : s) {
            if (c == '(') count++;
            else if (c == ')') count--;
            if (count < 0) return false;
        }
        return count == 0;
    }
};
```

---

## Dry Run — Backtracking

```
Input: ")("
Count: remL=1 (unmatched '('), remR=1 (unmatched ')')

┌────────────────────────────────────────────────────────────────┐
│ backtrack(")(", start=0, remL=1, remR=1)                       │
│                                                                  │
│  i=0, s[0]=')': remR>0 → try removing                          │
│    backtrack("(", 0, remL=1, remR=0)                            │
│      i=0, s[0]='(': remL>0 → try removing                      │
│        backtrack("", 0, remL=0, remR=0)                         │
│          remL==0 && remR==0 → isValid("") = true ✓             │
│          result = [""]                                           │
│                                                                  │
│  i=1, s[1]='(': remL>0 → try removing                          │
│    backtrack(")", 1, remL=0, remR=1)                            │
│      i=1: out of bounds. return.                                │
│      Wait — start=1, s.size()=1, i starts at 1 → loop empty   │
│      remL=0 but remR=1≠0 → can't reach base case. return.     │
│                                                                  │
│ Result: [""] ✓                                                   │
└────────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| BFS | O(N × 2^N) | O(2^N) | Worst case explores all subsets |
| Backtracking | O(2^N) | O(N) | Pruning makes it faster in practice |

In practice, the backtracking approach is much faster because:
- We know exactly how many brackets to remove
- Duplicate skipping avoids redundant paths

---

## Similar Problems
- [Valid Parentheses (LC #20)](https://leetcode.com/problems/valid-parentheses/)
- [Longest Valid Parentheses (LC #32)](https://leetcode.com/problems/longest-valid-parentheses/)
- [Minimum Remove to Make Valid Parentheses (LC #1249)](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/)

## Related Patterns
- [Backtracking](../../Patterns/33_Backtracking_Subsets_Perms.md)
- [Stack](../../Patterns/11_Monotonic_Stack.md)
