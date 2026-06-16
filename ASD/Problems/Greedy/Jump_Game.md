# Jump Game — LC #55

**Pattern:** Greedy Reach  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Microsoft  
**Link:** [LeetCode #55](https://leetcode.com/problems/jump-game/)

---

## Problem Statement

Given array `nums` where `nums[i]` is max jump length from position `i`, determine if you can reach the last index starting from index 0.

### Examples

```
Input: nums = [2,3,1,1,4]   Output: true  (0→1→4 or 0→2→3→4)
Input: nums = [3,2,1,0,4]   Output: false (stuck at index 3)
```

---

## 🔑 Hook
> "Track farthest reachable index. Scan left→right: if current index > farthest, you're stuck. Otherwise update farthest = max(farthest, i + nums[i])."

---

## Approach 1 — Brute Force DFS/BFS — O(2^N) / O(N²)

Try all possible jumps from each position recursively.

```cpp
bool canJump(vector<int>& nums) {
    return dfs(nums, 0);
}
bool dfs(vector<int>& nums, int pos) {
    if (pos >= nums.size() - 1) return true;
    for (int j = 1; j <= nums[pos]; j++)
        if (dfs(nums, pos + j)) return true;
    return false;
}
```

| Time | Space |
|------|-------|
| O(2^N) worst | O(N) recursion |

---

## Approach 2 — DP (Top-down with memo) — O(N²)

```cpp
bool canJump(vector<int>& nums) {
    int n = nums.size();
    vector<int> memo(n, -1);  // -1=unvisited, 0=can't, 1=can
    memo[n-1] = 1;
    
    function<bool(int)> dp = [&](int pos) -> bool {
        if (memo[pos] != -1) return memo[pos];
        int farthest = min(pos + nums[pos], n - 1);
        for (int j = pos + 1; j <= farthest; j++) {
            if (dp(j)) return memo[pos] = 1;
        }
        return memo[pos] = 0;
    };
    
    return dp(0);
}
```

| Time | Space |
|------|-------|
| O(N²) | O(N) |

---

## Approach 3 — Greedy (Farthest Reach) — O(N) ⭐ OPTIMAL

```cpp
bool canJump(vector<int>& nums) {
    int farthest = 0;
    
    for (int i = 0; i < nums.size(); i++) {
        if (i > farthest) return false;       // Can't reach this index
        farthest = max(farthest, i + nums[i]); // Update max reach
        if (farthest >= nums.size() - 1) return true;  // Early exit
    }
    
    return true;
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

---

## Approach 4 — Greedy (Backward) — O(N)

Work backwards: track last "good" position. If current can reach good position, update.

```cpp
bool canJump(vector<int>& nums) {
    int goal = nums.size() - 1;
    
    for (int i = nums.size() - 2; i >= 0; i--) {
        if (i + nums[i] >= goal) goal = i;  // Can reach goal from here
    }
    
    return goal == 0;
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DFS brute | O(2^N) | O(N) | Exponential |
| DP memo | O(N²) | O(N) | Quadratic |
| Greedy forward | O(N) | O(1) | Track farthest reach |
| Greedy backward | O(N) | O(1) | Track last good position |

---

## Similar Problems
- [Jump Game II (LC #45)](https://leetcode.com/problems/jump-game-ii/) — min jumps
- [Jump Game III (LC #1306)](https://leetcode.com/problems/jump-game-iii/)

## Related Patterns
- [Greedy General](../../Patterns/36_Greedy_General.md)
