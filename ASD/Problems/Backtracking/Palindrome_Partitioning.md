# Palindrome Partitioning — LC #131

**Pattern:** Backtracking + DP Precomputation  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #131](https://leetcode.com/problems/palindrome-partitioning/)

---

## Problem Statement

Given a string `s`, partition it such that every substring of the partition is a palindrome. Return all possible palindrome partitionings.

### Examples

```
Input: s = "aab"
Output: [["a","a","b"],["aa","b"]]
```

---

## 🔑 Hook
> "At each index, try every substring starting there. If it's a palindrome, recurse on the remaining. Precompute palindrome table for O(1) checks."

---

## Approach 1 — Backtracking with Online Palindrome Check — O(N × 2^N)

Check palindrome on-the-fly for each substring.

```cpp
vector<vector<string>> partition(string s) {
    vector<vector<string>> result;
    vector<string> path;
    
    function<void(int)> backtrack = [&](int start) {
        if (start == s.size()) {
            result.push_back(path);
            return;
        }
        
        for (int end = start; end < s.size(); end++) {
            if (isPalin(s, start, end)) {
                path.push_back(s.substr(start, end - start + 1));
                backtrack(end + 1);
                path.pop_back();
            }
        }
    };
    
    backtrack(0);
    return result;
}

bool isPalin(string& s, int l, int r) {
    while (l < r) {
        if (s[l++] != s[r--]) return false;
    }
    return true;
}
```

| Time | Space |
|------|-------|
| O(N × 2^N) | O(N) recursion + O(N) for substring |

---

## Approach 2 — Backtracking + DP Precomputation — O(N × 2^N) ⭐

Precompute `isPalin[i][j]` table so palindrome checks are O(1).

```cpp
vector<vector<string>> partition(string s) {
    int n = s.size();
    
    // Precompute palindrome table — O(N²)
    vector<vector<bool>> isPalin(n, vector<bool>(n, false));
    for (int i = n - 1; i >= 0; i--) {
        for (int j = i; j < n; j++) {
            if (s[i] == s[j] && (j - i <= 2 || isPalin[i+1][j-1])) {
                isPalin[i][j] = true;
            }
        }
    }
    
    vector<vector<string>> result;
    vector<string> path;
    
    function<void(int)> backtrack = [&](int start) {
        if (start == n) {
            result.push_back(path);
            return;
        }
        
        for (int end = start; end < n; end++) {
            if (isPalin[start][end]) {  // O(1) check
                path.push_back(s.substr(start, end - start + 1));
                backtrack(end + 1);
                path.pop_back();
            }
        }
    };
    
    backtrack(0);
    return result;
}
```

| Time | Space |
|------|-------|
| O(N × 2^N) | O(N²) for palindrome table |

---

## Visual Dry Run — s="aab"

```
backtrack(0):
  end=0: "a" is palindrome → path=["a"]
    backtrack(1):
      end=1: "a" is palindrome → path=["a","a"]
        backtrack(2):
          end=2: "b" is palindrome → path=["a","a","b"] → RESULT ✓
      end=2: "ab" not palindrome → skip
  end=1: "aa" is palindrome → path=["aa"]
    backtrack(2):
      end=2: "b" is palindrome → path=["aa","b"] → RESULT ✓
  end=2: "aab" not palindrome → skip

Result: [["a","a","b"], ["aa","b"]]
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Online check | O(N × 2^N) | O(N) | O(N) per palindrome check |
| DP precompute | O(N × 2^N) | O(N²) | O(1) per palindrome check |

---

## Similar Problems
- [Palindrome Partitioning II (LC #132)](https://leetcode.com/problems/palindrome-partitioning-ii/) — min cuts (DP)
- [Longest Palindromic Substring (LC #5)](https://leetcode.com/problems/longest-palindromic-substring/)

## Related Patterns
- [Backtracking Subsets/Perms](../../Patterns/33_Backtracking_Subsets_Perms.md)
