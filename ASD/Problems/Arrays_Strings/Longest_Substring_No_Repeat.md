# Longest Substring Without Repeating Characters — LC #3

**Pattern:** Sliding Window  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Meta, Microsoft, Bloomberg  
**Link:** [LeetCode #3](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

---

## Problem Statement

Find the length of the longest substring without repeating characters.

### Examples

```
Input: s = "abcabcbb"    Output: 3 ("abc")
Input: s = "pwwkew"      Output: 3 ("wke")
```

---

## 🔑 Core Intuition

> "Sliding window with hash set/map. Expand right. When duplicate found, shrink left until no duplicate."

---

## Approach 1 — Brute Force — O(N³)

Check all substrings, verify uniqueness.

## Approach 2 — Sliding Window + Set — O(N)

```cpp
int lengthOfLongestSubstring(string s) {
    unordered_set<char> window;
    int left = 0, maxLen = 0;
    
    for (int right = 0; right < s.size(); right++) {
        while (window.count(s[right])) {
            window.erase(s[left]);
            left++;
        }
        window.insert(s[right]);
        maxLen = max(maxLen, right - left + 1);
    }
    
    return maxLen;
}
```

## Approach 3 — Sliding Window + Map (Jump) — O(N) ⭐

```cpp
int lengthOfLongestSubstring(string s) {
    unordered_map<char, int> lastSeen;  // char → last index
    int left = 0, maxLen = 0;
    
    for (int right = 0; right < s.size(); right++) {
        if (lastSeen.count(s[right]) && lastSeen[s[right]] >= left) {
            left = lastSeen[s[right]] + 1;  // Jump left past duplicate
        }
        lastSeen[s[right]] = right;
        maxLen = max(maxLen, right - left + 1);
    }
    
    return maxLen;
}
```

| Approach | Time | Space |
|----------|------|-------|
| Set | O(N) worst 2N | O(min(N,26)) |
| Map (jump) | O(N) single pass | O(min(N,26)) ⭐ |

---

## Similar Problems
- [Longest Repeating Character Replacement (LC #424)](https://leetcode.com/problems/longest-repeating-character-replacement/)
- [Minimum Window Substring (LC #76)](https://leetcode.com/problems/minimum-window-substring/)
