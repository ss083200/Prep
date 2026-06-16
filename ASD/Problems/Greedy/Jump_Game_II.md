# Jump Game II — LC #45

**Pattern:** BFS / Greedy  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #45](https://leetcode.com/problems/jump-game-ii/)

---

## Problem Statement

Given array `nums`, find minimum number of jumps to reach last index. Guaranteed reachable.

### Examples

```
Input: nums = [2,3,1,1,4]   Output: 2  (jump 0→1, then 1→4)
Input: nums = [2,3,0,1,4]   Output: 2
```

---

## 🔑 Hook
> "BFS on indices: each 'level' = one jump. Track the farthest you can reach in this jump and when you must take the next jump."

---

## Approach 1 — DP — O(N²)

`dp[i]` = min jumps to reach index i.

```cpp
int jump(vector<int>& nums) {
    int n = nums.size();
    vector<int> dp(n, INT_MAX);
    dp[0] = 0;
    
    for (int i = 0; i < n; i++) {
        for (int j = 1; j <= nums[i] && i + j < n; j++) {
            dp[i + j] = min(dp[i + j], dp[i] + 1);
        }
    }
    
    return dp[n - 1];
}
```

| Time | Space |
|------|-------|
| O(N²) | O(N) |

---

## Approach 2 — Greedy (BFS-like) — O(N) ⭐ OPTIMAL

**Idea:** Implicit BFS. Track current jump's boundary (`end`) and farthest reachable. When you reach `end`, you must jump (increment count) and extend boundary.

```cpp
int jump(vector<int>& nums) {
    int jumps = 0, curEnd = 0, farthest = 0;
    
    for (int i = 0; i < nums.size() - 1; i++) {
        farthest = max(farthest, i + nums[i]);  // Farthest reachable
        
        if (i == curEnd) {    // Reached end of current jump's range
            jumps++;          // Must take another jump
            curEnd = farthest; // Next boundary
            if (curEnd >= nums.size() - 1) break;
        }
    }
    
    return jumps;
}
```

```
nums:     [2, 3, 1, 1, 4]
index:     0  1  2  3  4
           ^-----^        jump 1: from 0, can reach [1,2]
              ^--------^  jump 2: from [1,2], farthest=4 → done

jumps = 2
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DP | O(N²) | O(N) | Update all reachable from each |
| Greedy BFS | O(N) | O(1) | Level-by-level expansion |

---

## Similar Problems
- [Jump Game (LC #55)](https://leetcode.com/problems/jump-game/)
- [Minimum Operations to Make Binary Array 1 (LC #3191)](https://leetcode.com/problems/minimum-operations-to-make-binary-array-elements-equal-to-one-i/)

## Related Patterns
- [Greedy General](../../Patterns/36_Greedy_General.md)
