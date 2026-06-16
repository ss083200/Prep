# Longest String Chain — LC #1048

**Pattern:** LIS Variant / DP  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #1048](https://leetcode.com/problems/longest-string-chain/)

---

## Problem Statement

Given an array of words, `word1` is a predecessor of `word2` if you can insert exactly one letter into `word1` to make `word2`. Find the longest chain.

### Examples

```
Input: words = ["a","b","ba","bca","bda","bdca"]
Output: 4  ("a" → "ba" → "bda" → "bdca")
```

---

## Intuition

> **🔑 Hook: "Sort by length, then LIS-style DP with hash map. For each word, try removing each character — if predecessor exists in map, extend its chain."**

```
Sort by length: "a","b","ba","bca","bda","bdca"

For "bdca": remove each char → "dca","bca","bda","bdc"
  "bca" has chain 3, "bda" has chain 3
  dp["bdca"] = max(3,3) + 1 = 4 ✓
```

---

## Approach 1 — Brute Force DFS — O(N² × L)

**Idea:** For each word, DFS through all possible predecessors recursively.

```cpp
int longestStrChain(vector<string>& words) {
    unordered_set<string> wordSet(words.begin(), words.end());
    int maxLen = 1;
    for (auto& word : words)
        maxLen = max(maxLen, dfs(word, wordSet));
    return maxLen;
}

int dfs(string& word, unordered_set<string>& wordSet) {
    int best = 1;
    for (int i = 0; i < word.size(); i++) {
        string pred = word.substr(0, i) + word.substr(i + 1);
        if (wordSet.count(pred))
            best = max(best, 1 + dfs(pred, wordSet));
    }
    return best;
}
```

| Time | Space |
|------|-------|
| O(N × 2^L) worst case | O(N × L) |

---

## Approach 2 — DFS + Memoization

```cpp
int longestStrChain(vector<string>& words) {
    unordered_set<string> wordSet(words.begin(), words.end());
    unordered_map<string, int> memo;
    int maxLen = 1;
    for (auto& word : words)
        maxLen = max(maxLen, dfs(word, wordSet, memo));
    return maxLen;
}

int dfs(string word, unordered_set<string>& wordSet, unordered_map<string, int>& memo) {
    if (memo.count(word)) return memo[word];
    int best = 1;
    for (int i = 0; i < word.size(); i++) {
        string pred = word.substr(0, i) + word.substr(i+1);
        if (wordSet.count(pred))
            best = max(best, 1 + dfs(pred, wordSet, memo));
    }
    return memo[word] = best;
}
```

| Time | Space |
|------|-------|
| O(N × L²) | O(N × L) |

---

## Approach 3 — Bottom-Up HashMap DP ⭐ OPTIMAL

**Intuition:** Sort by length → process short words first. For each word, try removing each character to find predecessor. LIS-style.

```cpp
int longestStrChain(vector<string>& words) {
    sort(words.begin(), words.end(), [](auto& a, auto& b) {
        return a.size() < b.size();
    });
    
    unordered_map<string, int> dp;  // word → longest chain ending here
    int maxLen = 1;
    
    for (auto& word : words) {
        dp[word] = 1;
        for (int i = 0; i < word.size(); i++) {
            string pred = word.substr(0, i) + word.substr(i + 1);
            if (dp.count(pred)) {
                dp[word] = max(dp[word], dp[pred] + 1);
            }
        }
        maxLen = max(maxLen, dp[word]);
    }
    
    return maxLen;
}
```

| Time | Space |
|------|-------|
| O(N × L² + N log N) | O(N × L) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute DFS | O(N × 2^L) | O(N×L) | Recomputes |
| DFS + memo | O(N × L²) | O(N×L) | Top-down |
| Bottom-up HashMap | O(N × L²) | O(N×L) | Optimal ⭐ |

---

## Similar Problems
- [Longest Increasing Subsequence (LC #300)](https://leetcode.com/problems/longest-increasing-subsequence/)
- [Longest Word in Dictionary (LC #524)](https://leetcode.com/problems/longest-word-in-dictionary-through-deleting/)

## Related Patterns
- [LIS Pattern](../../Patterns/48_LIS.md)
