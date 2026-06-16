# Decode Ways — LC #91

**Pattern:** 1D DP  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google  
**Link:** [LeetCode #91](https://leetcode.com/problems/decode-ways/)

---

## Problem Statement

A message encoded by `'A'=1, 'B'=2, ..., 'Z'=26`. Given encoded digits string `s`, return the number of ways to decode it.

### Examples

```
Input: s = "12"    Output: 2  ("AB" or "L")
Input: s = "226"   Output: 3  ("BZ", "VF", "BBF")
Input: s = "06"    Output: 0  (leading zero invalid)
```

### Constraints
- `1 <= s.length <= 100`
- `s` contains only digits

---

## Intuition

> **🔑 Hook: "Like Climbing Stairs but with constraints: single digit valid if 1-9, two digits valid if 10-26. dp[i] = dp[i-1] (take 1) + dp[i-2] (take 2)."**

```
╔═══════════════════════════════════════════════════════════════╗
║  s = "226"                                                    ║
║                                                               ║
║  dp[0]=1 (base), dp[1]=1 ('2' valid)                        ║
║  dp[2]: single='2' valid → +dp[1]=1                          ║
║         pair='22' valid(10-26) → +dp[0]=1. dp[2]=2          ║
║  dp[3]: single='6' valid → +dp[2]=2                          ║
║         pair='26' valid(10-26) → +dp[1]=1. dp[3]=3 ✓        ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(2^N)

**Idea:** At each position, try taking 1 digit or 2 digits (if valid). Count paths to end.

```cpp
int numDecodings(string s) {
    return solve(s, 0);
}

int solve(string& s, int i) {
    if (i == s.size()) return 1;  // Successfully decoded entire string
    if (s[i] == '0') return 0;    // Leading zero: invalid
    
    // Take 1 digit
    int ways = solve(s, i + 1);
    
    // Take 2 digits (if valid: 10-26)
    if (i + 1 < s.size()) {
        int twoDigit = (s[i] - '0') * 10 + (s[i+1] - '0');
        if (twoDigit >= 10 && twoDigit <= 26)
            ways += solve(s, i + 2);
    }
    
    return ways;
}
```

| Time | Space |
|------|-------|
| O(2^N) | O(N) stack |

---

## Approach 2 — Memoization — O(N)

```cpp
int numDecodings(string s) {
    vector<int> memo(s.size(), -1);
    return solve(s, 0, memo);
}

int solve(string& s, int i, vector<int>& memo) {
    if (i == s.size()) return 1;
    if (s[i] == '0') return 0;
    if (memo[i] != -1) return memo[i];
    
    int ways = solve(s, i + 1, memo);
    if (i + 1 < s.size()) {
        int two = (s[i]-'0')*10 + (s[i+1]-'0');
        if (two >= 10 && two <= 26) ways += solve(s, i + 2, memo);
    }
    
    return memo[i] = ways;
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Approach 3 — Bottom-Up DP Array — O(N) time, O(N) space

```cpp
int numDecodings(string s) {
    int n = s.size();
    vector<int> dp(n + 1, 0);
    dp[n] = 1;  // Base: empty suffix = 1 way
    
    for (int i = n - 1; i >= 0; i--) {
        if (s[i] == '0') { dp[i] = 0; continue; }
        dp[i] = dp[i + 1];
        if (i + 1 < n) {
            int two = (s[i]-'0')*10 + (s[i+1]-'0');
            if (two <= 26) dp[i] += dp[i + 2];
        }
    }
    
    return dp[0];
}
```

---

## Approach 4 — Space Optimized — O(N) time, O(1) space ⭐ OPTIMAL

```cpp
int numDecodings(string s) {
    if (s[0] == '0') return 0;
    
    int prev2 = 1, prev1 = 1;  // dp[i+2], dp[i+1]
    
    for (int i = 1; i < s.size(); i++) {
        int curr = 0;
        
        // Single digit: valid if not '0'
        if (s[i] != '0') curr += prev1;
        
        // Two digits: valid if 10-26
        int twoDigit = (s[i-1] - '0') * 10 + (s[i] - '0');
        if (twoDigit >= 10 && twoDigit <= 26) curr += prev2;
        
        prev2 = prev1;
        prev1 = curr;
    }
    
    return prev1;
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^N) | O(N) | TLE |
| Memoization | O(N) | O(N) | Top-down |
| DP array | O(N) | O(N) | Bottom-up |
| Space optimized | O(N) | O(1) | Optimal ⭐ |

---

## Similar Problems
- [Climbing Stairs (LC #70)](https://leetcode.com/problems/climbing-stairs/)
- [Decode Ways II (LC #639)](https://leetcode.com/problems/decode-ways-ii/)

## Related Patterns
- [DP Fibonacci / Climbing](../../Patterns/44_DP_Fibonacci_Climbing.md)
