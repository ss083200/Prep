# Counting Bits — LC #338

**Pattern:** Bit Manipulation / DP  
**Difficulty:** Easy  
**Companies:** Google, Amazon  
**Link:** [LeetCode #338](https://leetcode.com/problems/counting-bits/)

---

## Problem Statement

Given integer `n`, return array `ans` where `ans[i]` is the number of 1's in binary representation of `i`.

### Examples

```
Input: n = 5
Output: [0,1,1,2,1,2]
Binary: 0=0, 1=1, 10=1, 11=2, 100=1, 101=2
```

---

## 🔑 Core Intuition

> "DP relation: countBits(i) = countBits(i >> 1) + (i & 1). Removing last bit gives a number we already computed."

---

## Approach 1 — Brute Force (__builtin_popcount) — O(N log N)

```cpp
vector<int> countBits(int n) {
    vector<int> ans(n + 1);
    for (int i = 0; i <= n; i++) ans[i] = __builtin_popcount(i);
    return ans;
}
```

## Approach 2 — DP (Right Shift) — O(N) ⭐

```cpp
vector<int> countBits(int n) {
    vector<int> ans(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        ans[i] = ans[i >> 1] + (i & 1);
        // i>>1 removes last bit, (i&1) adds it back if it was 1
    }
    return ans;
}
```

## Approach 3 — DP (Last Set Bit) — O(N) ⭐

```cpp
vector<int> countBits(int n) {
    vector<int> ans(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        ans[i] = ans[i & (i - 1)] + 1;  // Remove lowest set bit
    }
    return ans;
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Similar Problems
- [Number of 1 Bits (LC #191)](https://leetcode.com/problems/number-of-1-bits/)
- [Reverse Bits (LC #190)](https://leetcode.com/problems/reverse-bits/)
