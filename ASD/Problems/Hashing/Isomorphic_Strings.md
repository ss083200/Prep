# Isomorphic Strings — LC #205

**Pattern:** Two Hash Maps (Bijection)  
**Difficulty:** Easy  
**Companies:** Amazon, Google  
**Link:** [LeetCode #205](https://leetcode.com/problems/isomorphic-strings/)

---

## Problem Statement

Given two strings `s` and `t`, determine if they are **isomorphic**.

Two strings `s` and `t` are isomorphic if the characters in `s` can be replaced to get `t`.

All occurrences of a character must be replaced with another character while preserving the order of characters. **No two characters may map to the same character**, but a character may map to itself.

### Examples

**Example 1:**
```
Input: s = "egg", t = "add"
Output: true
Explanation: e→a, g→d (consistent throughout).
```

**Example 2:**
```
Input: s = "foo", t = "bar"
Output: false
Explanation: o would need to map to both a and r. Impossible.
```

**Example 3:**
```
Input: s = "paper", t = "title"
Output: true
```

### Constraints
- `1 <= s.length <= 5 * 10⁴`
- `t.length == s.length`
- `s` and `t` consist of any valid ASCII character.

---

## Intuition

> **🔑 Hook: "A two-way locked mapping."**
> The mapping must be a **bijection**: each `s` char maps to exactly one `t` char AND vice versa. A single map isn't enough — `"badc"→"baba"` would pass one-way but two different `s` chars (d, c) would collide onto the same `t` char. We must check *both directions*.

```
s = e g g        s = f o o
t = a d d        t = b a r
    │ │ │            │ │ │
    e→a              f→b
    g→d              o→a   then o→r ✗  CONFLICT → false
    g→d ✓

Clever trick: store the LAST position index at which each char appeared
(in both s-map and t-map). At every step the two stored positions must match.
```

**The index trick:** record `lastSeen[char] = i+1` for both strings. If `s[i]` and `t[i]` ever have different "last seen" values, the mapping broke. Using `i+1` lets `0` mean "never seen".

---

## Optimal — O(N) time, O(1) space (fixed 128 ASCII)

```cpp
bool isIsomorphic(string s, string t) {
    int ms[128] = {}, mt[128] = {};   // last-seen index (+1) for each char; 0 = unseen
    for (int i = 0; i < (int)s.size(); i++) {
        // Both chars must have appeared together (or both never) up to now.
        if (ms[(int)s[i]] != mt[(int)t[i]]) return false;
        ms[(int)s[i]] = i + 1;        // stamp current position (+1 so 0 stays 'unseen')
        mt[(int)t[i]] = i + 1;
    }
    return true;
}
```

**Why does matching last-seen indices enforce a bijection?** If `s[i]` previously appeared at the same step as `t[i]`, their histories line up perfectly. The moment one char repeats while its counterpart doesn't (or maps elsewhere), the stamps diverge → false.

### Dry Run — `s="foo"`, `t="bar"`
```
i=0 s=f t=b: ms[f]=0, mt[b]=0 equal ✓ → ms[f]=1, mt[b]=1
i=1 s=o t=a: ms[o]=0, mt[a]=0 equal ✓ → ms[o]=2, mt[a]=2
i=2 s=o t=r: ms[o]=2, mt[r]=0  NOT equal → return false ✓
```

---

## Alternative — two explicit maps (clearer)

```cpp
bool isIsomorphic(string s, string t) {
    unordered_map<char,char> s2t, t2s;
    for (int i = 0; i < (int)s.size(); i++) {
        char a = s[i], b = t[i];
        if (s2t.count(a) && s2t[a] != b) return false;  // a already maps elsewhere
        if (t2s.count(b) && t2s[b] != a) return false;  // b already taken by another
        s2t[a] = b; t2s[b] = a;
    }
    return true;
}
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Index stamps | O(N) | O(1) |
| Two maps | O(N) | O(N) |

---

## Similar Problems
- Word Pattern (LC #290) — same bijection idea with words
- Find and Replace Pattern (LC #890)

---

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)
