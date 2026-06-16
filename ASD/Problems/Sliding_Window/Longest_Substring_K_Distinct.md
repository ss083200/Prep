# Longest Substring with At Most K Distinct Characters — LC #340

**Pattern:** Variable Sliding Window  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #340](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/)

---

## Problem Statement

Given a string `s` and an integer `k`, return the length of the longest substring of `s` that contains at most `k` distinct characters.

### Examples

**Example 1:**
```
Input: s = "eceba", k = 2
Output: 3
Explanation: The substring is "ece" with length 3 (2 distinct characters: 'e' and 'c').
```

**Example 2:**
```
Input: s = "aa", k = 1
Output: 2
Explanation: The substring is "aa" with length 2.
```

### Constraints
- `1 <= s.length <= 5 × 10⁴`
- `0 <= k <= 50`

---

## Intuition

Classic **variable-size sliding window** with a constraint on distinct characters:
1. Expand right, adding characters to a frequency map.
2. When `map.size() > k` (too many distinct chars), shrink from left until we're back to ≤ k distinct.
3. Track the longest valid window.

The frequency map tells us both the count of each character and the number of distinct characters (map size).

---

## Optimal — O(N) time, O(K) space

```cpp
int lengthOfLongestSubstringKDistinct(string s, int k) {
    unordered_map<char, int> freq;
    int l = 0, best = 0;
    for (int r = 0; r < (int)s.size(); r++) {
        freq[s[r]]++;
        while ((int)freq.size() > k) {
            if (--freq[s[l]] == 0) freq.erase(s[l]);
            l++;
        }
        best = max(best, r - l + 1);
    }
    return best;
}
```

### Dry Run
```
s = "eceba", k = 2

r=0 'e': freq={e:1}, size=1<=2. best=1
r=1 'c': freq={e:1,c:1}, size=2<=2. best=2
r=2 'e': freq={e:2,c:1}, size=2<=2. best=3
r=3 'b': freq={e:2,c:1,b:1}, size=3>2!
  shrink: l=0 'e', freq[e]=1, size still 3. l=1
  shrink: l=1 'c', freq[c]=0, erase. freq={e:1,b:1}, size=2<=2. l=2
  best=max(3, 3-2+1=2)=3
r=4 'a': freq={e:1,b:1,a:1}, size=3>2!
  shrink: l=2 'e', freq[e]=0, erase. freq={b:1,a:1}, size=2<=2. l=3
  best=max(3, 4-3+1=2)=3

Result: 3 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N) | O(K) |

---

## Similar Problems
- Fruit Into Baskets (LC #904) — exactly k=2
- Longest Substring Without Repeating Characters (LC #3) — all distinct constraint
- Subarrays with K Different Integers (LC #992) — exactly k (uses atMost trick)

---

## Related Patterns
- [Sliding Window](../../Patterns/02_Sliding_Window.md)
