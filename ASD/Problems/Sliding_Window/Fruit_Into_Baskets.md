# Fruit Into Baskets — LC #904

**Pattern:** Variable Sliding Window  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #904](https://leetcode.com/problems/fruit-into-baskets/)

---

## Problem Statement

You are visiting a farm with a single row of fruit trees. Each tree produces one type of fruit (given by `fruits[i]`). You have **two baskets**, and each basket can only hold **one type** of fruit (unlimited quantity of that type).

Starting from any tree, pick fruits moving to the right. Once you reach a tree with a type that can't fit in your baskets, you must stop.

Return the **maximum** number of fruits you can pick.

### Examples

**Example 1:**
```
Input: fruits = [1, 2, 1]
Output: 3
Explanation: Pick all 3 fruits. Baskets hold types {1, 2}.
```

**Example 2:**
```
Input: fruits = [0, 1, 2, 2]
Output: 3
Explanation: Pick from tree 1 → [1, 2, 2]. Baskets hold types {1, 2}.
```

**Example 3:**
```
Input: fruits = [1, 2, 3, 2, 2]
Output: 4
Explanation: Pick from tree 1 → [2, 3, 2, 2]. Baskets hold types {2, 3}.
```

### Constraints
- `1 <= fruits.length <= 10⁵`
- `0 <= fruits[i] < fruits.length`

---

## Intuition

This is exactly **"Longest subarray with at most 2 distinct values"** disguised as a story problem.

Use a sliding window with a hash map tracking fruit types:
- Expand right, adding fruits to the map.
- When `map.size() > 2`, shrink from left until we're back to ≤ 2 types.
- Track the maximum window length.

---

## Optimal — O(N) time, O(1) space

```cpp
int totalFruit(vector<int>& fruits) {
    unordered_map<int, int> freq;
    int l = 0, best = 0;
    for (int r = 0; r < (int)fruits.size(); r++) {
        freq[fruits[r]]++;
        while ((int)freq.size() > 2) {
            if (--freq[fruits[l]] == 0) freq.erase(fruits[l]);
            l++;
        }
        best = max(best, r - l + 1);
    }
    return best;
}
```

### Dry Run
```
fruits = [1, 2, 3, 2, 2]

r=0: freq={1:1}, size=1<=2. best=1
r=1: freq={1:1, 2:1}, size=2<=2. best=2
r=2: freq={1:1, 2:1, 3:1}, size=3>2!
  shrink: l=0, freq[1]=0 → erase. freq={2:1, 3:1}. l=1. size=2<=2.
  best=max(2, 2-1+1=2)=2
r=3: freq={2:2, 3:1}, size=2<=2. best=max(2, 3)=3
r=4: freq={2:3, 3:1}, size=2<=2. best=max(3, 4)=4

Result: 4 ✓ (subarray [2, 3, 2, 2])
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N) | O(1) (map has at most 3 entries) |

---

## Similar Problems
- Longest Substring with At Most K Distinct Characters (LC #340) — generalized version
- Longest Substring Without Repeating Characters (LC #3)

---

## Related Patterns
- [Sliding Window](../../Patterns/02_Sliding_Window.md)
