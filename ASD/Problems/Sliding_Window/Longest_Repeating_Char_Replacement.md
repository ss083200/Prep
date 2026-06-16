# Longest Repeating Character Replacement — LC #424

**Pattern:** Variable Sliding Window  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #424](https://leetcode.com/problems/longest-repeating-character-replacement/)

---

## Problem Statement

You are given a string `s` and an integer `k`. You can choose any character of the string and change it to any other uppercase English character. You can perform this operation at most `k` times.

Return the length of the longest substring containing the same letter you can get after performing the above operations.

### Examples

**Example 1:**
```
Input: s = "ABAB", k = 2
Output: 4
Explanation: Replace the two 'A's with 'B's or vice versa → "BBBB" or "AAAA".
```

**Example 2:**
```
Input: s = "AABABBA", k = 1
Output: 4
Explanation: Replace the 'B' at index 3 → "AAAAABA". Longest run of 'A' = 4.
(Or replace A at index 0 → "BABABBA" doesn't help. Best is substring "AABA" → "AAAA")
```

### Constraints
- `1 <= s.length <= 10⁵`
- `s` consists of only uppercase English letters.
- `0 <= k <= s.length`

---

## Intuition

**Key Insight:** A window of length `L` is valid if the number of characters we need to replace ≤ k. The characters to replace = `L - (count of the most frequent character in the window)`.

So the condition is: `windowLen - maxFreq <= k`.

Strategy:
1. Expand window right, updating character frequencies.
2. Track `maxFreq` — the frequency of the most common character in the window.
3. If `windowLen - maxFreq > k`, shrink from the left.
4. Track the longest valid window.

**Subtle optimization:** We never decrease `maxFreq` when shrinking. This is safe because:
- A window can only produce a new best answer if `maxFreq` increases.
- A stale (too-high) `maxFreq` just prevents shrinking — it won't produce a wrong answer, just won't shrink as aggressively. The window size is monotonically non-decreasing.

---

## Optimal — O(N) time, O(26) space

```cpp
int characterReplacement(string s, int k) {
    int freq[26] = {};
    int l = 0, maxFreq = 0, best = 0;
    for (int r = 0; r < (int)s.size(); r++) {
        maxFreq = max(maxFreq, ++freq[s[r] - 'A']);
        while ((r - l + 1) - maxFreq > k) {   // need more than k replacements
            freq[s[l] - 'A']--;
            l++;
        }
        best = max(best, r - l + 1);
    }
    return best;
}
```

### Dry Run
```
s = "AABABBA", k = 1

r=0 'A': freq[A]=1, maxFreq=1. win=1, replace=1-1=0<=1 ✓. best=1
r=1 'A': freq[A]=2, maxFreq=2. win=2, replace=2-2=0<=1 ✓. best=2
r=2 'B': freq[B]=1, maxFreq=2. win=3, replace=3-2=1<=1 ✓. best=3
r=3 'A': freq[A]=3, maxFreq=3. win=4, replace=4-3=1<=1 ✓. best=4
r=4 'B': freq[B]=2, maxFreq=3. win=5, replace=5-3=2>1 ✗
  shrink: freq[A]=2, l=1. win=4, replace=4-3=1... wait maxFreq is stale(3)
  Actually: 4-3=1<=1 ✓. best stays 4.
r=5 'B': freq[B]=3, maxFreq=3. win=5, replace=5-3=2>1 ✗
  shrink: freq[A]=1, l=2. win=4, replace=4-3=1<=1 ✓. best=4.
r=6 'A': freq[A]=2, maxFreq=3. win=5, replace=5-3=2>1 ✗
  shrink: freq[B]=2, l=3. win=4, replace=4-3=1<=1 ✓. best=4.

Result: 4 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N) | O(1) (26 chars) |

---

## Similar Problems
- Longest Substring Without Repeating Characters (LC #3)
- Max Consecutive Ones III (LC #1004) — flip at most k zeros
- Longest Substring with At Most K Distinct Characters (LC #340)

---

## Related Patterns
- [Sliding Window](../../Patterns/02_Sliding_Window.md)
