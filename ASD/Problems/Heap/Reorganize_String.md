# Reorganize String — LC #767

**Pattern:** Heap / Greedy  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Meta  
**Link:** [LeetCode #767](https://leetcode.com/problems/reorganize-string/)

---

## Problem Statement

Given a string `s`, rearrange characters so that no two adjacent are the same. Return "" if impossible.

### Examples

```
Input: s = "aab"    Output: "aba"
Input: s = "aaab"   Output: ""
```

---

## 🔑 Core Intuition

> "Impossible if any character has frequency > (n+1)/2. Otherwise, greedily place the most frequent character, alternating."

---

## Approach 1 — Max-Heap Greedy — O(N log 26) ≈ O(N) ⭐

**Intuition:** Always pick the most frequent char that isn't the same as the last placed.

```cpp
string reorganizeString(string s) {
    vector<int> freq(26, 0);
    for (char c : s) freq[c - 'a']++;
    
    int n = s.size();
    for (int f : freq) if (f > (n + 1) / 2) return "";
    
    priority_queue<pair<int,char>> maxHeap;  // {count, char}
    for (int i = 0; i < 26; i++)
        if (freq[i] > 0) maxHeap.push({freq[i], 'a' + i});
    
    string result;
    while (maxHeap.size() >= 2) {
        auto [cnt1, ch1] = maxHeap.top(); maxHeap.pop();
        auto [cnt2, ch2] = maxHeap.top(); maxHeap.pop();
        
        result += ch1;
        result += ch2;
        
        if (cnt1 - 1 > 0) maxHeap.push({cnt1 - 1, ch1});
        if (cnt2 - 1 > 0) maxHeap.push({cnt2 - 1, ch2});
    }
    
    if (!maxHeap.empty()) result += maxHeap.top().second;
    return result;
}
```

---

## Approach 2 — Even/Odd Index Placement — O(N)

**Intuition:** Place the most frequent char at even indices (0, 2, 4...), then fill remaining at odd indices.

```cpp
string reorganizeString(string s) {
    vector<int> freq(26, 0);
    int n = s.size();
    for (char c : s) freq[c - 'a']++;
    
    int maxFreq = 0, maxChar = 0;
    for (int i = 0; i < 26; i++) {
        if (freq[i] > maxFreq) { maxFreq = freq[i]; maxChar = i; }
    }
    if (maxFreq > (n + 1) / 2) return "";
    
    string result(n, ' ');
    int idx = 0;
    
    // Place most frequent at even indices first
    while (freq[maxChar] > 0) {
        result[idx] = 'a' + maxChar;
        idx += 2;
        freq[maxChar]--;
    }
    
    // Place remaining characters
    for (int i = 0; i < 26; i++) {
        while (freq[i] > 0) {
            if (idx >= n) idx = 1;  // Switch to odd indices
            result[idx] = 'a' + i;
            idx += 2;
            freq[i]--;
        }
    }
    
    return result;
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Max-Heap | O(N) | O(26) | Intuitive ⭐ |
| Index placement | O(N) | O(N) | Clever trick |

---

## Similar Problems
- [Task Scheduler (LC #621)](https://leetcode.com/problems/task-scheduler/)
- [Rearrange String K Distance Apart (LC #358)](https://leetcode.com/problems/rearrange-string-k-distance-apart/)
