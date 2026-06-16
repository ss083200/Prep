# Partition Labels — LC #763

**Pattern:** Greedy + Last Occurrence  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #763](https://leetcode.com/problems/partition-labels/)

---

## Problem Statement

Partition string `s` into as many parts as possible so that each letter appears in at most one part. Return list of partition sizes.

### Examples

```
Input: s = "ababcbacadefegdehijhklij"
Output: [9,7,8]
  "ababcbaca" | "defegde" | "hijhklij"
```

---

## 🔑 Hook
> "For each character, find its LAST occurrence. Current partition must extend to cover all last occurrences of chars seen so far. When current index == partition end, cut."

---

## Approach 1 — Brute Force (check each split) — O(N × 26)

For each potential split point, verify no character crosses it.

---

## Approach 2 — Greedy with Last Occurrence — O(N) ⭐ OPTIMAL

```cpp
vector<int> partitionLabels(string s) {
    // Step 1: Record last occurrence of each character
    int lastIdx[26] = {};
    for (int i = 0; i < s.size(); i++)
        lastIdx[s[i] - 'a'] = i;
    
    // Step 2: Greedy scan
    vector<int> result;
    int start = 0, end = 0;
    
    for (int i = 0; i < s.size(); i++) {
        end = max(end, lastIdx[s[i] - 'a']);  // Extend partition
        
        if (i == end) {           // Reached the end of this partition
            result.push_back(end - start + 1);
            start = end + 1;
        }
    }
    
    return result;
}
```

```
s = "ababcbacadefegdehijhklij"
     ^       ^      ^       ^
     |       |      |       |
   start   end   start    end
   
Char 'a': last at 8 → end=8
Char 'b': last at 5 → end stays 8
At i=8: i==end → partition [0,8] size=9
At i=15: i==end → partition [9,15] size=7
At i=23: i==end → partition [16,23] size=8
```

| Time | Space |
|------|-------|
| O(N) | O(1) — 26 chars |

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| Brute force | O(N × 26) | O(26) |
| Greedy | O(N) | O(1) |

---

## Similar Problems
- [Merge Intervals (LC #56)](https://leetcode.com/problems/merge-intervals/)
- [Non-overlapping Intervals (LC #435)](https://leetcode.com/problems/non-overlapping-intervals/)

## Related Patterns
- [Greedy Interval Scheduling](../../Patterns/35_Greedy_Interval_Scheduling.md)
