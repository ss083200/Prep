# Word Break — LC #139

**Pattern:** 1D DP + Trie/HashSet  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Meta, Microsoft  
**Link:** [LeetCode #139](https://leetcode.com/problems/word-break/)

---

## Problem Statement

Given a string `s` and a dictionary `wordDict`, return `true` if `s` can be segmented into a space-separated sequence of one or more dictionary words.

### Examples

```
Input:  s = "leetcode", wordDict = ["leet","code"]
Output: true ("leet" + "code")

Input:  s = "applepenapple", wordDict = ["apple","pen"]
Output: true ("apple" + "pen" + "apple")

Input:  s = "catsandog", wordDict = ["cats","dog","sand","and","cat"]
Output: false
```

### Constraints
- `1 <= s.length <= 300`
- `1 <= wordDict.length <= 1000`
- `1 <= wordDict[i].length <= 20`

---

## Intuition

> **🔑 Hook: "dp[i] = can s[0..i-1] be segmented? Try every split j: if dp[j]==true AND s[j..i-1] is in dictionary → dp[i]=true."**

```
╔═══════════════════════════════════════════════════════════════════╗
║  DP TABLE — s = "leetcode"                                        ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  dp[i] = true if s[0..i-1] can be segmented                     ║
║  dp[0] = true (empty string)                                     ║
║                                                                   ║
║  Check all splits: dp[i] = any dp[j] && s[j..i-1] in dict?      ║
║                                                                   ║
║  i=4: s[0..3]="leet" → dp[0]=T && "leet" in dict → dp[4]=T    ║
║  i=8: s[4..7]="code" → dp[4]=T && "code" in dict → dp[8]=T    ║
║                                                                   ║
║  Answer: dp[8] = true ✓                                         ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(2^N) ❌ TLE

**Idea:** Try every possible prefix. If it's a word, recurse on remaining suffix.

```cpp
bool wordBreak(string s, vector<string>& wordDict) {
    unordered_set<string> dict(wordDict.begin(), wordDict.end());
    return solve(s, dict, 0);
}

bool solve(string& s, unordered_set<string>& dict, int start) {
    if (start == s.size()) return true;  // Entire string segmented!
    
    for (int end = start + 1; end <= s.size(); end++) {
        // Try substring s[start..end-1] as a word
        if (dict.count(s.substr(start, end - start))) {
            if (solve(s, dict, end)) return true;  // Recurse on remainder
        }
    }
    return false;  // No valid segmentation found
}
```

| Time | Space |
|------|-------|
| O(2^N) worst case | O(N) recursion depth |

---

## Approach 2 — Top-Down Memoization — O(N² × L)

**Intuition:** Subproblem = "can s[i..end] be segmented?" Only N unique start positions → cache them.

```cpp
bool wordBreak(string s, vector<string>& wordDict) {
    unordered_set<string> dict(wordDict.begin(), wordDict.end());
    vector<int> memo(s.size(), -1);  // -1=unknown, 0=false, 1=true
    return solve(s, dict, 0, memo);
}

bool solve(string& s, unordered_set<string>& dict, int start, vector<int>& memo) {
    if (start == s.size()) return true;
    if (memo[start] != -1) return memo[start];
    
    for (int end = start + 1; end <= s.size(); end++) {
        if (dict.count(s.substr(start, end - start)) && solve(s, dict, end, memo)) {
            memo[start] = 1;
            return true;
        }
    }
    
    memo[start] = 0;
    return false;
}
```

| Time | Space |
|------|-------|
| O(N² × L) | O(N) |

---

## Approach 3 — Bottom-Up DP — O(N² × L) ⭐ OPTIMAL

**Intuition:** dp[i] = "can s[0..i-1] be segmented?" For each position i, check all possible last-word splits.

```cpp
bool wordBreak(string s, vector<string>& wordDict) {
    unordered_set<string> dict(wordDict.begin(), wordDict.end());
    int n = s.size();
    vector<bool> dp(n + 1, false);
    dp[0] = true;  // Empty string is always segmentable
    
    for (int i = 1; i <= n; i++) {
        for (int j = 0; j < i; j++) {
            // If s[0..j-1] is segmentable AND s[j..i-1] is a word
            if (dp[j] && dict.count(s.substr(j, i - j))) {
                dp[i] = true;
                break;  // Found one valid split
            }
        }
    }
    
    return dp[n];
}
```

**Optimized — limit by max word length:**
```cpp
bool wordBreak(string s, vector<string>& wordDict) {
    unordered_set<string> dict(wordDict.begin(), wordDict.end());
    int n = s.size();
    int maxLen = 0;
    for (auto& w : wordDict) maxLen = max(maxLen, (int)w.size());
    
    vector<bool> dp(n + 1, false);
    dp[0] = true;
    
    for (int i = 1; i <= n; i++) {
        for (int len = 1; len <= min(i, maxLen); len++) {
            if (dp[i - len] && dict.count(s.substr(i - len, len))) {
                dp[i] = true;
                break;
            }
        }
    }
    
    return dp[n];
}
```

| Time | Space |
|------|-------|
| O(N × L × L) where L=max word length | O(N) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^N) | O(N) | Exponential |
| Memoization | O(N² × L) | O(N) | Top-down |
| Bottom-up DP | O(N² × L) | O(N) | Optimal ⭐ |
| Optimized (max len) | O(N × L²) | O(N) | Best practical |

---

## Similar Problems
- [Word Break II (LC #140)](https://leetcode.com/problems/word-break-ii/) — return all segmentations
- [Concatenated Words (LC #472)](https://leetcode.com/problems/concatenated-words/)

## Related Patterns
- [DP String](../../Patterns/53_DP_String.md)
