# Permutation in String — LC #567

**Pattern:** Fixed Sliding Window + Frequency Match  
**Difficulty:** Medium  
**Companies:** Microsoft, Amazon  
**Link:** [LeetCode #567](https://leetcode.com/problems/permutation-in-string/)

---

## Problem Statement

Given two strings `s1` and `s2`, return `true` if `s2` contains a permutation of `s1`, or `false` otherwise.

In other words, return `true` if one of `s1`'s permutations is a substring of `s2`.

### Examples

**Example 1:**
```
Input: s1 = "ab", s2 = "eidbaooo"
Output: true
Explanation: s2 contains one permutation of s1: "ba".
```

**Example 2:**
```
Input: s1 = "ab", s2 = "eidboaoo"
Output: false
```

### Constraints
- `1 <= s1.length, s2.length <= 10⁴`
- `s1` and `s2` consist of lowercase English letters.

---

## Intuition

A permutation of `s1` is just an anagram — same character frequencies, any order. So we need to find a **window of size `len(s1)`** in `s2` that has the same character frequencies as `s1`.

**Approach:** Fixed-size sliding window of length `m = len(s1)`:
1. Count frequencies of `s1` in a `freq[26]` array.
2. Slide a window of size `m` across `s2`.
3. When a character enters the window and it was "needed" (`freq[c] > 0`), decrement `need` counter.
4. When a character exits the window and restoring it makes it "needed again" (`freq[c] > 0` after increment), increment `need`.
5. If `need == 0`, all characters are satisfied → return true.

---

## Optimal — O(N) time, O(1) space

```cpp
bool checkInclusion(string s1, string s2) {
    int m = s1.size(), n = s2.size();
    if (m > n) return false;
    int freq[26] = {};
    for (char c : s1) freq[c - 'a']++;
    int need = m;
    for (int r = 0; r < n; r++) {
        if (freq[s2[r] - 'a']-- > 0) need--;          // entering char was needed
        if (r >= m && ++freq[s2[r - m] - 'a'] > 0) need++;  // exiting char now needed
        if (need == 0) return true;
    }
    return false;
}
```

### Dry Run
```
s1 = "ab", s2 = "eidbaooo"
freq = {a:1, b:1}, need=2, m=2

r=0 'e': freq[e]=-1 (was 0, not needed). need=2.
r=1 'i': freq[i]=-1. need=2. Exit r-m=0 'e': freq[e]=0, not >0.
r=2 'd': freq[d]=-1. need=2. Exit r-m=1 'i': freq[i]=0, not >0.
r=3 'b': freq[b]=0 (was 1 > 0) → need=1. Exit r-m=2 'd': freq[d]=0, not >0.
r=4 'a': freq[a]=0 (was 1 > 0) → need=0 → return true! ✓

Window at r=4: s2[3..4] = "ba" which is a permutation of "ab".
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N) | O(1) (26 chars) |

---

## Similar Problems
- Find All Anagrams in a String (LC #438) — same logic, collect all positions
- Minimum Window Substring (LC #76) — variable window version

---

## Related Patterns
- [Sliding Window](../../Patterns/02_Sliding_Window.md)
