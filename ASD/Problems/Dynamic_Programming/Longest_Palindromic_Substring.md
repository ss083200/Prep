# Longest Palindromic Substring — LC #5

**Pattern:** Expand from Center / 2D DP  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft, Google  
**Link:** [LeetCode #5](https://leetcode.com/problems/longest-palindromic-substring/)

---

## Problem Statement

Given a string `s`, return the longest palindromic substring in `s`.

### Examples

```
Input: s = "babad"    Output: "bab" (or "aba")
Input: s = "cbbd"     Output: "bb"
```

### Constraints
- `1 <= s.length <= 1000`

---

## Intuition

> **🔑 Hook: "Expand from every center (N odd + N-1 even centers). Each expansion is O(N) worst case → O(N²) total. Simpler than DP."**

```
╔═══════════════════════════════════════════════════════════════╗
║  EXPAND FROM CENTER                                           ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  s = "babad"                                                 ║
║                                                               ║
║  Centers (2N-1 total = 9):                                   ║
║  b | a | b | a | d                                           ║
║  0  0.5  1  1.5  2  2.5  3  3.5  4                         ║
║                                                               ║
║  Expand from center 2 (char 'b'):                            ║
║    "b" → check s[1]==s[3]? 'a'=='a' → "aba"                 ║
║    → check s[0]==s[4]? 'b'=='d' → NO. Longest = "bab"      ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force — O(N³)

**Idea:** Check every substring (N² of them), verify if palindrome (O(N) each).

```cpp
string longestPalindrome(string s) {
    int n = s.size();
    string res = "";
    
    for (int i = 0; i < n; i++) {
        for (int j = i; j < n; j++) {
            string sub = s.substr(i, j - i + 1);
            if (isPalindrome(sub) && sub.size() > res.size())
                res = sub;
        }
    }
    return res;
}

bool isPalindrome(string& s) {
    int l = 0, r = s.size() - 1;
    while (l < r) if (s[l++] != s[r--]) return false;
    return true;
}
```

| Time | Space |
|------|-------|
| O(N³) | O(1) |

---

## Approach 2 — 2D DP — O(N²) time, O(N²) space

**Intuition:** dp[i][j] = true if s[i..j] is a palindrome. Build from shorter to longer.

```cpp
string longestPalindrome(string s) {
    int n = s.size(), start = 0, maxLen = 1;
    vector<vector<bool>> dp(n, vector<bool>(n, false));
    
    // All single chars are palindromes
    for (int i = 0; i < n; i++) dp[i][i] = true;
    
    // Check length 2
    for (int i = 0; i < n-1; i++) {
        if (s[i] == s[i+1]) {
            dp[i][i+1] = true;
            start = i; maxLen = 2;
        }
    }
    
    // Length 3 and above
    for (int len = 3; len <= n; len++) {
        for (int i = 0; i <= n - len; i++) {
            int j = i + len - 1;
            if (s[i] == s[j] && dp[i+1][j-1]) {
                dp[i][j] = true;
                start = i; maxLen = len;
            }
        }
    }
    
    return s.substr(start, maxLen);
}
```

| Time | Space |
|------|-------|
| O(N²) | O(N²) |

---

## Approach 3 — Expand from Center — O(N²) time, O(1) space ⭐ OPTIMAL

**Intuition:** A palindrome expands symmetrically from its center. There are 2N-1 possible centers (N for odd-length, N-1 for even-length). For each center, expand outward while characters match.

```cpp
string longestPalindrome(string s) {
    int n = s.size(), start = 0, maxLen = 1;
    
    auto expand = [&](int l, int r) {
        while (l >= 0 && r < n && s[l] == s[r]) {
            if (r - l + 1 > maxLen) {
                start = l;
                maxLen = r - l + 1;
            }
            l--; r++;
        }
    };
    
    for (int i = 0; i < n; i++) {
        expand(i, i);     // Odd-length: center at i
        expand(i, i+1);   // Even-length: center between i and i+1
    }
    
    return s.substr(start, maxLen);
}
```

| Time | Space |
|------|-------|
| O(N²) | O(1) |

**Why this is preferred over DP:** Same time complexity but O(1) space vs O(N²).

---

## Approach 4 — Manacher's Algorithm — O(N) 🏆

Linear time! Uses symmetry of already-found palindromes to skip redundant expansion. Complex to implement in interviews — know it exists but expand-from-center is usually sufficient.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute force | O(N³) | O(1) | Check all substrings |
| 2D DP | O(N²) | O(N²) | Wastes space |
| Expand from center | O(N²) | O(1) | Optimal for interviews ⭐ |
| Manacher's | O(N) | O(N) | Theoretical best |

---

## Similar Problems
- [Longest Palindromic Subsequence (LC #516)](https://leetcode.com/problems/longest-palindromic-subsequence/)
- [Palindrome Partitioning (LC #131)](https://leetcode.com/problems/palindrome-partitioning/)
- [Palindromic Substrings (LC #647)](https://leetcode.com/problems/palindromic-substrings/)

## Related Patterns
- [DP String](../../Patterns/53_DP_String.md)
