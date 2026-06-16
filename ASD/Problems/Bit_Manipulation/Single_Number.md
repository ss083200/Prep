# Single Number — LC #136

**Pattern:** Bit Manipulation (XOR)  
**Difficulty:** Easy  
**Companies:** Amazon, Google, Microsoft  
**Link:** [LeetCode #136](https://leetcode.com/problems/single-number/)

---

## Problem Statement

Every element appears twice except one. Find the single one in O(1) space.

### Examples

```
Input: nums = [4,1,2,1,2]    Output: 4
```

---

## 🔑 Core Intuition

> "XOR properties: a ^ a = 0, a ^ 0 = a, XOR is commutative/associative. XOR all numbers → duplicates cancel, single remains."

---

## Approach 1 — Hash Set — O(N) time, O(N) space

```cpp
int singleNumber(vector<int>& nums) {
    unordered_set<int> seen;
    for (int n : nums) {
        if (seen.count(n)) seen.erase(n);
        else seen.insert(n);
    }
    return *seen.begin();
}
```

## Approach 2 — XOR — O(N) time, O(1) space ⭐

```cpp
int singleNumber(vector<int>& nums) {
    int result = 0;
    for (int n : nums) result ^= n;
    return result;
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

---

## Variants

### Single Number II (LC #137) — Every element 3 times, find single

```cpp
int singleNumber(vector<int>& nums) {
    int ones = 0, twos = 0;
    for (int n : nums) {
        ones = (ones ^ n) & ~twos;
        twos = (twos ^ n) & ~ones;
    }
    return ones;
}
```

### Single Number III (LC #260) — Two elements appear once

```cpp
vector<int> singleNumber(vector<int>& nums) {
    int xorAll = 0;
    for (int n : nums) xorAll ^= n;
    
    int diffBit = xorAll & (-xorAll);  // Rightmost set bit
    int a = 0, b = 0;
    for (int n : nums) {
        if (n & diffBit) a ^= n;
        else b ^= n;
    }
    return {a, b};
}
```

---

## Similar Problems
- [Missing Number (LC #268)](https://leetcode.com/problems/missing-number/)
- [Counting Bits (LC #338)](https://leetcode.com/problems/counting-bits/)
