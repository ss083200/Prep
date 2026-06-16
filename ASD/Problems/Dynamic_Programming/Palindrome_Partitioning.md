# Palindrome Partitioning — LC #131

**Pattern:** Backtracking + DP  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #131](https://leetcode.com/problems/palindrome-partitioning/)

---

## Problem Statement

Given a string `s`, partition it such that every substring is a palindrome. Return all possible palindrome partitionings.

### Examples

```
Input: s = "aab"    Output: [["a","a","b"],["aa","b"]]
Input: s = "a"      Output: [["a"]]
```

---

## Intuition

> **🔑 Hook: "Backtracking: at each index, try every substring starting there. If it's a palindrome, recurse on the rest. Precompute palindrome table for O(1) checks."**

```
         "aab"
        /     \
    "a"|"ab"   "aa"|"b"
      /             \
  "a"|"b"           "b" ✓
    /
  "b" ✓
```

---

## Approach 1 — Naive Backtracking — O(N × 2^N)

**Idea:** At each index, try all substrings. Check palindrome inline (O(N) per check).

```cpp
vector<vector<string>> partition(string s) {
    vector<vector<string>> result;
    vector<string> path;
    backtrack(s, 0, path, result);
    return result;
}

void backtrack(string& s, int start, vector<string>& path, vector<vector<string>>& result) {
    if (start == s.size()) {
        result.push_back(path);
        return;
    }
    for (int end = start; end < s.size(); end++) {
        if (isPalindrome(s, start, end)) {
            path.push_back(s.substr(start, end - start + 1));
            backtrack(s, end + 1, path, result);
            path.pop_back();
        }
    }
}

bool isPalindrome(string& s, int l, int r) {
    while (l < r) if (s[l++] != s[r--]) return false;
    return true;
}
```

| Time | Space |
|------|-------|
| O(N × 2^N) | O(N) path depth |

---

## Approach 2 — Backtracking + Precomputed Palindrome Table ⭐ OPTIMAL

**Intuition:** Precompute isPalin[i][j] in O(N²) so each palindrome check is O(1). Saves repeated work in backtracking.

```cpp
vector<vector<string>> partition(string s) {
    int n = s.size();
    // Precompute: isPalin[i][j] = true if s[i..j] is palindrome
    vector<vector<bool>> isPalin(n, vector<bool>(n, false));
    for (int i = n-1; i >= 0; i--)
        for (int j = i; j < n; j++)
            isPalin[i][j] = (s[i] == s[j]) && (j - i <= 2 || isPalin[i+1][j-1]);
    
    vector<vector<string>> result;
    vector<string> path;
    
    function<void(int)> backtrack = [&](int start) {
        if (start == n) {
            result.push_back(path);
            return;
        }
        for (int end = start; end < n; end++) {
            if (isPalin[start][end]) {  // O(1) check!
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

## Related: Palindrome Partitioning II (LC #132) — Min Cuts

**Different problem:** Find MINIMUM number of cuts so every part is palindrome.

```cpp
int minCut(string s) {
    int n = s.size();
    vector<vector<bool>> isPalin(n, vector<bool>(n, false));
    for (int i = n-1; i >= 0; i--)
        for (int j = i; j < n; j++)
            isPalin[i][j] = (s[i] == s[j]) && (j-i <= 2 || isPalin[i+1][j-1]);
    
    vector<int> dp(n, INT_MAX);  // dp[i] = min cuts for s[0..i]
    for (int i = 0; i < n; i++) {
        if (isPalin[0][i]) { dp[i] = 0; continue; }
        for (int j = 1; j <= i; j++)
            if (isPalin[j][i]) dp[i] = min(dp[i], dp[j-1] + 1);
    }
    return dp[n-1];
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Naive backtracking | O(N × 2^N) | O(N) | Palindrome check inline |
| Precomputed + backtrack | O(N × 2^N) | O(N²) | O(1) palindrome check ⭐ |
| Min cuts (LC#132) | O(N²) | O(N²) | Different problem |

---

## Similar Problems
- [Palindrome Partitioning II (LC #132)](https://leetcode.com/problems/palindrome-partitioning-ii/) — min cuts
- [Longest Palindromic Substring (LC #5)](https://leetcode.com/problems/longest-palindromic-substring/)

## Related Patterns
- [Backtracking](../../Patterns/30_Backtracking.md)
