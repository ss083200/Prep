# Minimum Window Substring — LC #76

**Pattern:** Variable Sliding Window  
**Difficulty:** Hard  
**Companies:** Google, Meta, Amazon  
**Link:** [LeetCode #76](https://leetcode.com/problems/minimum-window-substring/)

---

## Problem Statement

Given two strings `s` and `t` of lengths `m` and `n` respectively, return the **minimum window substring** of `s` such that every character in `t` (**including duplicates**) is included in the window. If there is no such substring, return the empty string `""`.

The testcases are generated such that the answer is **unique**.

### Examples

**Example 1:**
```
Input: s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
Explanation: The minimum window substring "BANC" includes 'A', 'B', and 'C' from t.
```

**Example 2:**
```
Input: s = "a", t = "a"
Output: "a"
Explanation: The entire string s is the minimum window.
```

**Example 3:**
```
Input: s = "a", t = "aa"
Output: ""
Explanation: Both 'a's from t must be included. Since s only has one 'a', no valid window exists.
```

### Constraints
- `m == s.length`, `n == t.length`
- `1 <= m, n <= 10⁵`
- `s` and `t` consist of uppercase and lowercase English letters.

**Follow-up:** Could you find an algorithm that runs in O(m + n) time?

---

## Intuition

Classic **shrinkable sliding window** pattern:
1. Expand the window by moving `r` right until the window contains all characters of `t`.
2. Once valid, try to **shrink** from the left (`l++`) to find the minimum valid window.
3. Track the minimum length window found.

**Key trick:** Use a frequency array `need[128]`. Decrement when a character enters the window, increment when it leaves. Track `required` = count of characters still needed. When `required == 0`, the window is valid.

Characters not in `t` will have `need[c] <= 0`, so they don't affect `required`.

---

## Optimal — O(|s| + |t|) time, O(1) space

```cpp
string minWindow(string s, string t) {
    int need[128] = {};
    for (char c : t) need[c]++;
    int required = t.size();
    int l = 0, minLen = INT_MAX, minStart = 0;
    
    for (int r = 0; r < (int)s.size(); r++) {
        if (need[s[r]]-- > 0) required--;    // useful char consumed
        
        while (required == 0) {               // window valid → try shrink
            if (r - l + 1 < minLen) {
                minLen = r - l + 1;
                minStart = l;
            }
            if (++need[s[l]] > 0) required++; // releasing a needed char
            l++;
        }
    }
    return minLen == INT_MAX ? "" : s.substr(minStart, minLen);
}
```

### Dry Run
```
s = "ADOBECODEBANC", t = "ABC"
need: A=1, B=1, C=1, required=3

r=0 'A': need[A]=0, required=2
r=1 'D': need[D]=-1 (not needed)
r=2 'O': need[O]=-1
r=3 'B': need[B]=0, required=1
r=4 'E': need[E]=-1
r=5 'C': need[C]=0, required=0 → VALID! window="ADOBEC" len=6
  shrink: l=0 'A', need[A]=1>0 → required=1, l=1. Window invalid.
  minLen=6, minStart=0

r=9 'A': need[A]=0, required drops... eventually:
r=10 'N': ...
r=11 'C': need[C]=0, required=0 → window="BANC" len=4
  shrink: l=9 'B', need[B]=1>0 → required=1, l=10.
  minLen=4, minStart=9

Result: s.substr(9, 4) = "BANC" ✓
```

### Why `need[c]` can go negative
If a character appears more times in the window than in `t`, `need[c]` goes negative. This means we have "extras." Only when releasing a character causes `need[c] > 0` do we actually lose a required character.

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(|s| + |t|) | O(1) (128-size array) |

Each character is added and removed from the window at most once → O(2|s|) = O(|s|).

---

## Similar Problems
- Permutation in String (LC #567) — fixed window version
- Find All Anagrams in a String (LC #438)
- Substring with Concatenation of All Words (LC #30)

---

## Related Patterns
- [Sliding Window](../../Patterns/02_Sliding_Window.md)
