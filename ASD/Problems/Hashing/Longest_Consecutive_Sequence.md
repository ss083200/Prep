# Longest Consecutive Sequence — LC #128

**Pattern:** Hash Set  
**Difficulty:** Medium  
**Companies:** Google, Amazon, Meta  
**Link:** [LeetCode #128](https://leetcode.com/problems/longest-consecutive-sequence/)

---

## Problem Statement

Given an unsorted array of integers `nums`, return *the length of the longest consecutive elements sequence*.

You must write an algorithm that runs in **O(n)** time.

### Examples

**Example 1:**
```
Input: nums = [100,4,200,1,3,2]
Output: 4
Explanation: The longest consecutive sequence is [1, 2, 3, 4]. Length 4.
```

**Example 2:**
```
Input: nums = [0,3,7,2,5,8,4,6,0,1]
Output: 9
```

### Constraints
- `0 <= nums.length <= 10⁵`
- `-10⁹ <= nums[i] <= 10⁹`

---

## Intuition

> **🔑 Hook: "Only start counting from a sequence's true beginning."**
> Sorting would be O(N log N) — too slow per the constraint. Instead dump everything into a set (O(1) lookups). A number `x` is the **start** of a streak only if `x-1` is NOT in the set. From each start, walk `x, x+1, x+2, …` counting. Each number is visited at most twice → O(N).

```
nums = [100, 4, 200, 1, 3, 2]   set = {100,4,200,1,3,2}

Is it a START?  (start = (x-1) NOT in set)
  1  → 0 not in set → START → walk 1,2,3,4 → length 4 ✅
  2  → 1 in set     → skip (not a start)
  3  → 2 in set     → skip
  4  → 3 in set     → skip
  100→ 99 not in set→ START → walk 100 → length 1
  200→ 199 not set  → START → length 1

answer = 4
```

**Why is this O(N) and not O(N²)?** The inner `while` only runs for sequence *starts*. A number in the middle of a run is never a start, so the total work across all walks is bounded by N.

---

## Optimal — O(N) time, O(N) space

```cpp
int longestConsecutive(vector<int>& nums) {
    unordered_set<int> s(nums.begin(), nums.end());  // O(1) membership tests; dedups too
    int ans = 0;
    for (int n : s) {
        if (!s.count(n - 1)) {          // n has no left neighbour → it's a sequence START
            int cur = n, len = 1;
            while (s.count(cur + 1)) {  // extend right as far as possible
                cur++;
                len++;
            }
            ans = max(ans, len);
        }
    }
    return ans;
}
```

### Dry Run — `nums = [100,4,200,1,3,2]`
```
set = {1,2,3,4,100,200}
n=1: 0 not in set → start. walk 1→2→3→4 (5 not in set) → len=4 → ans=4
n=2: 1 in set → skip
n=3: 2 in set → skip
n=4: 3 in set → skip
n=100: 99 not in set → start. 101 not in set → len=1
n=200: 199 not in set → start. len=1
return 4 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Sort + scan | O(N log N) | O(1) |
| Hash set | O(N) | O(N) |

---

## Similar Problems
- Longest Consecutive Sequence in a Binary Tree (LC #298)
- Binary Tree Longest Consecutive Sequence II (LC #549)

---

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)
