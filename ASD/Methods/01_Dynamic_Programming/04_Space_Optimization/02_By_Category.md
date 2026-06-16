# Space Optimization — Detailed By Category

> For each DP category, this file shows the **full 2D code** and the **space-optimized version** side by side, with an explanation of WHY the optimization works.

---

## Category 1: Fibonacci/Linear → O(1)

### Pattern: dp[i] depends on dp[i-1] and dp[i-2] only

```
BEFORE: vector<int> dp(n+1)  →  O(n)
AFTER:  int oneBack, twoBack  →  O(1)

WHY: Once we've computed dp[i], we never need dp[i-3], dp[i-4], etc.
     We only look back 2 steps at most.
```

### House Robber II (LC 213) — O(1) with Two Passes

```cpp
int rob(vector<int>& nums) {
    int n = nums.size();
    if (n == 1) return nums[0];
    
    // Can't rob both first and last (they're adjacent in a circle)
    // Pass 1: rob from house 0 to n-2
    // Pass 2: rob from house 1 to n-1
    // Answer: max of both passes
    
    auto robRange = [&](int start, int end) -> int {
        int twoBack = 0, oneBack = 0;
        for (int i = start; i <= end; i++) {
            int current = max(oneBack, twoBack + nums[i]);
            twoBack = oneBack;
            oneBack = current;
        }
        return oneBack;
    };
    
    return max(robRange(0, n - 2), robRange(1, n - 1));
}
```

---

## Category 2: 0/1 Knapsack → O(W) with Backward Inner Loop

### Pattern: dp[i][w] depends on dp[i-1][w] and dp[i-1][w - weight[i]]

```
BEFORE: dp[n+1][W+1]  →  O(n × W)
AFTER:  dp[W+1]       →  O(W)

WHY: Each row only depends on the PREVIOUS row.
     Backward inner loop ensures we don't corrupt prev-row values.
```

### Target Sum (LC 494) — 0/1 Knapsack Transformation

The trick: partition into two groups P (positive) and N (negative).
`P - N = target` and `P + N = totalSum` → `P = (target + totalSum) / 2`

Now it's "count subsets that sum to P" — classic 0/1 knapsack.

```cpp
int findTargetSumWays(vector<int>& nums, int target) {
    int totalSum = accumulate(nums.begin(), nums.end(), 0);
    
    // P = (target + totalSum) / 2 must be non-negative integer
    if ((target + totalSum) % 2 != 0 || abs(target) > totalSum) return 0;
    int subsetSum = (target + totalSum) / 2;
    
    // Count subsets summing to subsetSum — 0/1 knapsack
    vector<int> dp(subsetSum + 1, 0);
    dp[0] = 1;  // empty subset sums to 0
    
    for (int num : nums) {
        // BACKWARD: each number used at most once
        for (int s = subsetSum; s >= num; s--) {
            dp[s] += dp[s - num];
        }
    }
    
    return dp[subsetSum];
}
```

### Partition Equal Subset Sum (LC 416) — Same Pattern

```cpp
bool canPartition(vector<int>& nums) {
    int total = accumulate(nums.begin(), nums.end(), 0);
    if (total % 2 != 0) return false;
    int target = total / 2;
    
    vector<bool> dp(target + 1, false);
    dp[0] = true;
    
    for (int num : nums) {
        // BACKWARD: each item once
        for (int t = target; t >= num; t--) {
            dp[t] = dp[t] || dp[t - num];
        }
    }
    
    return dp[target];
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  BACKWARD LOOP TRACE — nums = [1, 5, 11, 5], target = 11            ║
║                                                                        ║
║  Initially: dp = [T, F, F, F, F, F, F, F, F, F, F, F]               ║
║                                                                        ║
║  Process num=1 (backward from 11 to 1):                               ║
║    dp[1] = dp[1] || dp[0] = F || T = T                               ║
║    dp = [T, T, F, F, F, F, F, F, F, F, F, F]                         ║
║                                                                        ║
║  Process num=5 (backward from 11 to 5):                               ║
║    dp[6] = dp[6] || dp[1] = T                                        ║
║    dp[5] = dp[5] || dp[0] = T                                        ║
║    dp = [T, T, F, F, F, T, T, F, F, F, F, F]                         ║
║                                                                        ║
║  Process num=11 (backward from 11 to 11):                             ║
║    dp[11] = dp[11] || dp[0] = T  ← FOUND!                           ║
║                                                                        ║
║  If we went FORWARD: dp[1]=T would make dp[2]=T (using 1 twice!)    ║
║  Backward prevents this.                                              ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Category 3: Unbounded Knapsack → O(W) with Forward Inner Loop

### Pattern: dp[i][w] depends on dp[i-1][w] and dp[i][w - weight[i]] (same row!)

```
BEFORE: dp[n+1][W+1]  →  O(n × W)
AFTER:  dp[W+1]       →  O(W)

WHY: "Same row" dependency means we WANT the updated value — forward loop does exactly this.
```

### Coin Change II (LC 518) — Combinations

```cpp
int change(int amount, vector<int>& coins) {
    vector<int> dp(amount + 1, 0);
    dp[0] = 1;
    
    for (int coin : coins) {  // outer: coin type (avoids duplicate counting)
        // FORWARD: can reuse same coin
        for (int a = coin; a <= amount; a++) {
            dp[a] += dp[a - coin];
        }
    }
    
    return dp[amount];
}
```

### Rod Cutting — Same Structure

```cpp
int rodCutting(vector<int>& prices, int n) {
    // prices[i] = price of rod of length i+1
    vector<int> dp(n + 1, 0);  // dp[len] = max revenue for rod of length len
    
    for (int cutLen = 1; cutLen <= n; cutLen++) {
        // FORWARD: can make same cut multiple times
        for (int len = cutLen; len <= n; len++) {
            dp[len] = max(dp[len], dp[len - cutLen] + prices[cutLen - 1]);
        }
    }
    
    return dp[n];
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  0/1 vs UNBOUNDED — The ONLY difference is inner loop direction:     ║
║                                                                        ║
║  0/1 KNAPSACK (each item once):                                       ║
║    for item in items:                                                  ║
║      for w = W down to weight[item]:   ← BACKWARD                    ║
║        dp[w] = max(dp[w], dp[w-wt] + val)                            ║
║                                                                        ║
║  UNBOUNDED KNAPSACK (items reusable):                                 ║
║    for item in items:                                                  ║
║      for w = weight[item] up to W:     ← FORWARD                     ║
║        dp[w] = max(dp[w], dp[w-wt] + val)                            ║
║                                                                        ║
║  That's it. Same code, different loop direction. Memorize this.       ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Category 4: Two-Sequence (LCS family) → O(n) with Diagonal Trick

### Pattern: dp[i][j] depends on dp[i-1][j-1], dp[i-1][j], dp[i][j-1]

```
BEFORE: dp[m+1][n+1]  →  O(m × n)
AFTER:  dp[n+1] + prevDiagonal variable  →  O(n)

WHY: Only previous row matters. But dp[i-1][j-1] gets overwritten
     when we update dp[j-1]. Save it first!
```

### Edit Distance (LC 72) — Two Rows Approach

```cpp
int minDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    vector<int> prev(n + 1), curr(n + 1);
    
    // Base: converting empty word1 prefix to word2 prefix of length j
    for (int j = 0; j <= n; j++) prev[j] = j;
    
    for (int i = 1; i <= m; i++) {
        curr[0] = i;  // converting word1 prefix of length i to empty
        
        for (int j = 1; j <= n; j++) {
            if (word1[i - 1] == word2[j - 1]) {
                curr[j] = prev[j - 1];     // diagonal: no operation
            } else {
                curr[j] = 1 + min({
                    prev[j - 1],            // replace (diagonal)
                    prev[j],                // delete (above)
                    curr[j - 1]             // insert (left)
                });
            }
        }
        swap(prev, curr);
    }
    
    return prev[n];
}
```

### Distinct Subsequences (LC 115) — Single Row + Variable

```cpp
int numDistinct(string s, string t) {
    int m = s.size(), n = t.size();
    vector<unsigned long long> dp(n + 1, 0);
    dp[0] = 1;  // empty t is subsequence of anything
    
    // Process s characters one by one (outer loop = rows)
    for (int i = 0; i < m; i++) {
        // BACKWARD on j to preserve dp[j-1] from previous row
        for (int j = min(i + 1, n); j >= 1; j--) {
            if (s[i] == t[j - 1]) {
                dp[j] += dp[j - 1];  // dp[j-1] is still from prev row (backward!)
            }
        }
    }
    
    return dp[n];
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  WHY backward for Distinct Subsequences?                              ║
║                                                                        ║
║  dp[j] += dp[j-1]   means dp[i][j] += dp[i-1][j-1]                 ║
║                                                                        ║
║  If we go forward: dp[j-1] has ALREADY been updated for row i        ║
║    → we'd use dp[i][j-1] instead of dp[i-1][j-1] → WRONG           ║
║                                                                        ║
║  If we go backward: dp[j-1] has NOT been updated yet                 ║
║    → it still holds dp[i-1][j-1] → CORRECT                          ║
║                                                                        ║
║  Same reasoning as 0/1 knapsack! "Need previous row's value"        ║
║  → backward inner loop.                                               ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Category 5: Grid → O(n) Single Row

### Pattern: dp[r][c] depends on dp[r-1][c] and dp[r][c-1]

```
BEFORE: dp[m][n]  →  O(m × n)
AFTER:  dp[n]     →  O(n)

WHY: Process row by row. dp[c] = value from above (previous row);
     dp[c-1] = value from left (current row, already updated). Perfect!
```

### Maximal Square (LC 221)

```cpp
int maximalSquare(vector<vector<char>>& matrix) {
    int m = matrix.size(), n = matrix[0].size();
    vector<int> dp(n + 1, 0);
    int maxSide = 0, prevDiagonal = 0;
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            int temp = dp[j];  // save dp[i-1][j] before overwriting
            
            if (matrix[i - 1][j - 1] == '1') {
                // dp[j] = 1 + min(left, above, diagonal)
                dp[j] = 1 + min({dp[j - 1], dp[j], prevDiagonal});
                maxSide = max(maxSide, dp[j]);
            } else {
                dp[j] = 0;
            }
            
            prevDiagonal = temp;  // for next j, this becomes dp[i-1][j+1-1]
        }
        prevDiagonal = 0;  // reset for next row (dp[i-1][-1] doesn't exist)
    }
    
    return maxSide * maxSide;
}
```

### Dungeon Game (LC 174) — Backward Grid

```cpp
int calculateMinimumHP(vector<vector<int>>& dungeon) {
    int m = dungeon.size(), n = dungeon[0].size();
    vector<int> dp(n + 1, INT_MAX);
    dp[n - 1] = 1;  // need at least 1 HP at princess cell
    
    // Fill backward (bottom-right to top-left)
    for (int i = m - 1; i >= 0; i--) {
        for (int j = n - 1; j >= 0; j--) {
            int minHpNeeded = min(dp[j], dp[j + 1]) - dungeon[i][j];
            dp[j] = max(1, minHpNeeded);  // need at least 1 HP to stay alive
        }
        dp[n] = INT_MAX;  // reset sentinel for next row
    }
    
    return dp[0];
}
```

---

## Category 6: State Machine → O(1) Named Variables

### Pattern: dp[i][state] where state ∈ {0, 1, 2, ...} (small set)

```
BEFORE: dp[n][k]  →  O(n × k)  where k is tiny (2-3)
AFTER:  k variables  →  O(1)

WHY: Each day only needs previous day's states. k is constant (2-3).
```

### Best Time Buy/Sell with Transaction Fee (LC 714)

```cpp
int maxProfit(vector<int>& prices, int fee) {
    // Two states: holding or not holding stock
    int notHolding = 0;               // max profit when NOT holding
    int holding = -prices[0];          // max profit when holding (bought day 0)
    
    for (int i = 1; i < prices.size(); i++) {
        int newNotHolding = max(notHolding, holding + prices[i] - fee);
        int newHolding = max(holding, notHolding - prices[i]);
        
        notHolding = newNotHolding;
        holding = newHolding;
    }
    
    return notHolding;
}
```

### Best Time Buy/Sell with k Transactions (LC 188)

```cpp
int maxProfit(int k, vector<int>& prices) {
    if (prices.empty()) return 0;
    
    // dp[j][0] = max profit with j transactions remaining, not holding
    // dp[j][1] = max profit with j transactions remaining, holding
    vector<array<int, 2>> dp(k + 1, {0, INT_MIN});
    dp[0][0] = 0;  // 0 transactions, not holding
    
    for (int price : prices) {
        for (int j = k; j >= 1; j--) {
            // If holding: can sell (uses a transaction)
            dp[j][0] = max(dp[j][0], dp[j][1] + price);
            // If not holding: can buy
            dp[j][1] = max(dp[j][1], dp[j - 1][0] - price);
        }
    }
    
    return dp[k][0];
}
```

---

## Category 7: Interval DP — Usually CANNOT Optimize

### Why it can't be reduced:

```
dp[i][j] depends on dp[i][k] and dp[k+1][j] for all k in (i..j)

This means we need ARBITRARY access to cells in the same row AND column.
We can't discard any row or column — all intervals might be needed.
```

### Burst Balloons (LC 312) — Must Keep Full Table

```cpp
int maxCoins(vector<int>& nums) {
    int n = nums.size();
    // Add boundary balloons with value 1
    vector<int> balloons(n + 2);
    balloons[0] = balloons[n + 1] = 1;
    for (int i = 0; i < n; i++) balloons[i + 1] = nums[i];
    
    // dp[i][j] = max coins from bursting all balloons in range (i, j) exclusive
    vector<vector<int>> dp(n + 2, vector<int>(n + 2, 0));
    
    // Fill by increasing interval length
    for (int len = 1; len <= n; len++) {
        for (int left = 0; left + len + 1 <= n + 1; left++) {
            int right = left + len + 1;
            
            // Try each balloon k as the LAST one to burst in (left, right)
            for (int k = left + 1; k < right; k++) {
                int coins = balloons[left] * balloons[k] * balloons[right];
                dp[left][right] = max(dp[left][right],
                    dp[left][k] + coins + dp[k][right]);
            }
        }
    }
    
    return dp[0][n + 1];
}
```

---

## Summary: Inner Loop Direction Cheat Sheet

```
╔══════════════════════════════════════════════════════════════════════╗
║  When collapsing 2D → 1D, the inner loop direction matters:        ║
║                                                                      ║
║  BACKWARD inner loop when:                                           ║
║    • 0/1 Knapsack (use item once)                                   ║
║    • Target Sum (assign each number once)                            ║
║    • Distinct Subsequences (need prev-row diagonal)                  ║
║    • Partition Equal Subset Sum (each element once)                   ║
║    Rule: "I need values from the PREVIOUS iteration of outer loop"  ║
║                                                                      ║
║  FORWARD inner loop when:                                            ║
║    • Unbounded Knapsack (reuse items)                                ║
║    • Coin Change / Coin Change II (unlimited coins)                  ║
║    • Rod Cutting (can make same cut repeatedly)                      ║
║    • Unique Paths / Min Path Sum (dp[j-1] from CURRENT row is fine) ║
║    Rule: "I need values from the CURRENT iteration of outer loop"   ║
║                                                                      ║
║  EITHER direction (with prevDiagonal trick) when:                    ║
║    • LCS / Edit Distance (need prev-row, curr-row, AND diagonal)    ║
║    → Typically forward + save prevDiagonal before overwriting        ║
╚══════════════════════════════════════════════════════════════════════╝
```
