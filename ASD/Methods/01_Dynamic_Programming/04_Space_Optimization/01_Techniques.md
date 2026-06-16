# Space Optimization in DP

> **Core idea:** If `dp[i]` only depends on the previous 1-2 rows (not the entire table), you don't need to store the whole table. Keep only what you need.

---

## The Optimization Levels

```mermaid
flowchart TD
    A["Full Table<br/>O(n×m) or O(n²)"] --> B["Rolling Array<br/>O(2 rows) = O(m)"]
    B --> C["Single Row + Variables<br/>O(m) or O(1)"]
    
    A2["Full 1D Table<br/>O(n)"] --> B2["Two Variables<br/>O(1)"]
```

| Level | Space | When Possible |
|-------|-------|---------------|
| Full table | O(n×m) | Always works, needed for path reconstruction |
| Two rows (rolling) | O(m) | dp[i] depends only on dp[i-1] |
| Single row (in-place) | O(m) | dp[i][j] depends on dp[i-1][j] and dp[i-1][j-1] only |
| O(1) variables | O(1) | dp[i] depends on dp[i-1] and dp[i-2] only |

---

## When Can You Space-Optimize?

```
╔════════════════════════════════════════════════════════════════════════╗
║  ASK: "How many PREVIOUS rows does my current row need?"             ║
║                                                                        ║
║  • Needs only row i-1 → keep 2 rows (or even 1 with care)           ║
║  • Needs rows i-1 AND i-2 → keep 3 rows                             ║
║  • Needs ALL previous rows → CANNOT optimize (rare)                  ║
║                                                                        ║
║  For 1D:                                                              ║
║  • Needs dp[i-1] and dp[i-2] → just 2 variables                     ║
║  • Needs dp[i-1] only → just 1 variable                             ║
║                                                                        ║
║  CAVEAT: Space optimization DESTROYS the table. If you need to       ║
║  reconstruct the actual solution (not just the value), keep full     ║
║  table OR store the choices separately.                               ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Pattern 1: 1D DP → O(1) Variables

### Example: Climbing Stairs / Fibonacci

`dp[i] = dp[i-1] + dp[i-2]` → only needs last TWO values.

```cpp
// Full table: O(n)
int climbStairs_full(int n) {
    vector<int> dp(n + 1);
    dp[0] = 1; dp[1] = 1;
    for (int i = 2; i <= n; i++) dp[i] = dp[i-1] + dp[i-2];
    return dp[n];
}

// Space optimized: O(1)
int climbStairs(int n) {
    int twoBack = 1, oneBack = 1;  // dp[0], dp[1]
    
    for (int i = 2; i <= n; i++) {
        int current = oneBack + twoBack;
        twoBack = oneBack;
        oneBack = current;
    }
    
    return oneBack;
}
```

### Example: House Robber

`dp[i] = max(dp[i-1], dp[i-2] + nums[i])` → only needs last two.

```cpp
int rob(vector<int>& nums) {
    int n = nums.size();
    if (n == 1) return nums[0];
    
    int twoBack = 0;           // dp[i-2]
    int oneBack = nums[0];     // dp[i-1]
    
    for (int i = 1; i < n; i++) {
        int current = max(oneBack, twoBack + nums[i]);
        twoBack = oneBack;
        oneBack = current;
    }
    
    return oneBack;
}
```

---

## Pattern 2: 2D DP → 1D (Rolling Array)

### When it works:

`dp[i][j]` depends ONLY on `dp[i-1][...]` (previous row).

### Example: Unique Paths

```
dp[i][j] = dp[i-1][j] + dp[i][j-1]
```

Depends on: previous row same column + current row previous column.

```cpp
// Full 2D: O(m×n)
int uniquePaths_full(int m, int n) {
    vector<vector<int>> dp(m, vector<int>(n, 1));
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[i][j] = dp[i-1][j] + dp[i][j-1];
    return dp[m-1][n-1];
}

// Space optimized: O(n) — single row!
int uniquePaths(int m, int n) {
    vector<int> dp(n, 1);  // first row: all 1s
    
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            // dp[j] currently holds dp[i-1][j] (previous row, same col)
            // dp[j-1] already holds dp[i][j-1] (current row, prev col — updated this iter)
            dp[j] = dp[j] + dp[j - 1];
        }
    }
    
    return dp[n - 1];
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  WHY THIS WORKS:                                                      ║
║                                                                        ║
║  When computing dp[j] for row i:                                      ║
║  • dp[j] (before update) = value from row i-1 (exactly what we need!)║
║  • dp[j-1] (after update) = value from row i (already computed!)     ║
║                                                                        ║
║  The 1D array naturally holds:                                        ║
║  [updated_row_i, updated_row_i, ..., old_row_i-1, old_row_i-1]      ║
║     ← already processed →        ← not yet processed →               ║
║                                                                        ║
║  Processing left→right gives us exactly the right values!            ║
╚════════════════════════════════════════════════════════════════════════╝
```

### Example: LCS (Longest Common Subsequence)

```
dp[i][j] depends on dp[i-1][j-1], dp[i-1][j], dp[i][j-1]
```

Needs: previous row (two cells) + current row (one cell). Can use 1D + one extra variable!

```cpp
// Full 2D: O(m×n)
int lcs_full(string text1, string text2) {
    int m = text1.size(), n = text2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++)
            dp[i][j] = text1[i-1] == text2[j-1] 
                      ? dp[i-1][j-1] + 1 
                      : max(dp[i-1][j], dp[i][j-1]);
    return dp[m][n];
}

// Space optimized: O(n) — single row + one variable
int longestCommonSubsequence(string text1, string text2) {
    int m = text1.size(), n = text2.size();
    vector<int> dp(n + 1, 0);
    
    for (int i = 1; i <= m; i++) {
        int prevDiagonal = 0;  // this holds dp[i-1][j-1]
        
        for (int j = 1; j <= n; j++) {
            int temp = dp[j];  // save dp[i-1][j] before overwriting
            
            if (text1[i - 1] == text2[j - 1]) {
                dp[j] = prevDiagonal + 1;    // dp[i-1][j-1] + 1
            } else {
                dp[j] = max(dp[j], dp[j - 1]);  // max(dp[i-1][j], dp[i][j-1])
            }
            
            prevDiagonal = temp;  // temp was dp[i-1][j], becomes dp[i-1][j+1-1] next iter
        }
    }
    
    return dp[n];
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  The key trick: save the "diagonal" value before overwriting it.     ║
║                                                                        ║
║  Before updating dp[j]:                                               ║
║    dp[j]   = dp[i-1][j]  (not yet updated = previous row)           ║
║    dp[j-1] = dp[i][j-1]  (already updated = current row)            ║
║    prevDiagonal = dp[i-1][j-1]  (saved from last iteration)         ║
║                                                                        ║
║  After updating dp[j]:                                                ║
║    dp[j] = dp[i][j]  (now holds current row value)                   ║
║    prevDiagonal = old dp[j] = dp[i-1][j]                             ║
║      (which becomes dp[i-1][(j+1)-1] for the next j iteration)      ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Pattern 3: 0/1 Knapsack — Backward Inner Loop

### The Critical Trick

For 0/1 knapsack (use each item at most once), the inner loop must go **backward** to avoid using the same item twice:

```cpp
// 2D version
for (int i = 1; i <= n; i++) {
    for (int w = 0; w <= capacity; w++) {
        dp[i][w] = dp[i-1][w];  // don't take item i
        if (w >= weight[i]) {
            dp[i][w] = max(dp[i][w], dp[i-1][w - weight[i]] + value[i]);
        }
    }
}

// 1D space-optimized version
for (int i = 0; i < n; i++) {
    // BACKWARD to ensure dp[w - weight[i]] is from PREVIOUS row
    for (int w = capacity; w >= weight[i]; w--) {
        dp[w] = max(dp[w], dp[w - weight[i]] + value[i]);
    }
}
```

```mermaid
flowchart TD
    A["Why backward?"] --> B["Forward: dp[w] uses dp[w-weight]<br/>which was ALREADY updated for item i<br/>→ item i counted MULTIPLE times!"]
    A --> C["Backward: dp[w] uses dp[w-weight]<br/>which is STILL from row i-1<br/>→ item i counted at most ONCE ✓"]
```

### Comparison: 0/1 vs Unbounded Knapsack

```cpp
// 0/1 Knapsack (each item ONCE) — backward inner loop
for (int i = 0; i < n; i++)
    for (int w = capacity; w >= weight[i]; w--)  // ← BACKWARD
        dp[w] = max(dp[w], dp[w - weight[i]] + value[i]);

// Unbounded Knapsack (items reusable) — forward inner loop
for (int i = 0; i < n; i++)
    for (int w = weight[i]; w <= capacity; w++)  // ← FORWARD
        dp[w] = max(dp[w], dp[w - weight[i]] + value[i]);
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  RULE OF THUMB:                                                       ║
║                                                                        ║
║  • Item usable ONCE → inner loop BACKWARD (0/1 knapsack)            ║
║  • Item usable UNLIMITED → inner loop FORWARD (unbounded knapsack)   ║
║                                                                        ║
║  Applications:                                                         ║
║  • Partition Equal Subset Sum → 0/1 → backward                       ║
║  • Coin Change → unbounded → forward                                 ║
║  • Coin Change II → unbounded → forward                              ║
║  • Target Sum → 0/1 → backward                                       ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Pattern 4: Edit Distance — Two Rows

```
dp[i][j] depends on dp[i-1][j-1], dp[i-1][j], dp[i][j-1]
```

Same as LCS: needs previous row + current row. Use two 1D arrays:

```cpp
int minDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    vector<int> prev(n + 1), curr(n + 1);
    
    // Base case: prev = dp[0][...] = cost of inserting j chars
    for (int j = 0; j <= n; j++) prev[j] = j;
    
    for (int i = 1; i <= m; i++) {
        curr[0] = i;  // cost of deleting i chars
        
        for (int j = 1; j <= n; j++) {
            if (word1[i - 1] == word2[j - 1]) {
                curr[j] = prev[j - 1];  // no operation needed
            } else {
                curr[j] = 1 + min({
                    prev[j - 1],  // replace
                    prev[j],      // delete
                    curr[j - 1]   // insert
                });
            }
        }
        
        swap(prev, curr);  // current becomes previous for next row
    }
    
    return prev[n];
}
```

---

## Pattern 5: Stock Problems — Small State Variables

When the second dimension is tiny (holding = 0/1), just use named variables:

```cpp
// Buy/Sell with Cooldown — 2D: dp[day][holding]
// Space: just 3 variables instead of 2D table

int maxProfit(vector<int>& prices) {
    int n = prices.size();
    
    int notHolding = 0;       // dp[i][0]: max profit not holding stock
    int holding = -prices[0]; // dp[i][1]: max profit holding stock
    int cooldown = 0;         // profit state after selling (cooldown day)
    
    for (int i = 1; i < n; i++) {
        int newNotHolding = max(notHolding, cooldown);
        int newHolding = max(holding, notHolding - prices[i]);
        int newCooldown = holding + prices[i];  // sell today
        
        notHolding = newNotHolding;
        holding = newHolding;
        cooldown = newCooldown;
    }
    
    return max(notHolding, cooldown);
}
```

---

## Pattern 6: Coin Change II — Column-only Dependency

Remember: `dp[i][j] = dp[i+1][j] + dp[i][j - coins[i]]`

- Depends on next row same column → when we loop backward on `i`, previous row is naturally in the array
- Depends on same row earlier column → forward loop on `j`

```cpp
int change(int amount, vector<int>& coins) {
    // Collapse from dp[coinIdx][amount] to just dp[amount]
    vector<int> dp(amount + 1, 0);
    dp[0] = 1;  // one way to make amount 0
    
    for (int coin : coins) {  // outer loop = coin index (replaces row)
        for (int remaining = coin; remaining <= amount; remaining++) {  // forward = unbounded
            dp[remaining] += dp[remaining - coin];
        }
    }
    
    return dp[amount];
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  Why outer=coins, inner=amount (and not reversed)?                    ║
║                                                                        ║
║  outer=coins, inner=amount → COMBINATIONS (each coin processed once) ║
║    [1,2,5], amount=5:                                                  ║
║    Process coin 1: dp = [1, 1, 1, 1, 1, 1]                           ║
║    Process coin 2: dp = [1, 1, 2, 2, 3, 3]                           ║
║    Process coin 5: dp = [1, 1, 2, 2, 3, 4]  → 4 combinations        ║
║                                                                        ║
║  outer=amount, inner=coins → PERMUTATIONS (order matters)            ║
║    This gives a DIFFERENT answer (9 permutations for amount=5)       ║
║    Because for amount=3: [1,2] and [2,1] both counted.              ║
║                                                                        ║
║  The loop nesting IS the difference between combinations/perms!      ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Complete Summary: Space Optimization Recipes

| Problem | Full Space | Optimized | How |
|---------|-----------|-----------|-----|
| Fibonacci/Climbing | O(n) | O(1) | Two variables |
| House Robber | O(n) | O(1) | Two variables |
| Coin Change | O(n) | O(n) — already 1D | Can't reduce further |
| LCS | O(m×n) | O(min(m,n)) | 1D + prevDiagonal variable |
| Edit Distance | O(m×n) | O(min(m,n)) | Two rows (prev + curr) |
| Unique Paths | O(m×n) | O(n) | Single row, forward fill |
| 0/1 Knapsack | O(n×W) | O(W) | Single row, **backward** fill |
| Unbounded Knapsack | O(n×W) | O(W) | Single row, **forward** fill |
| Coin Change II | O(n×amount) | O(amount) | Single row, coin outer loop |
| Stock Cooldown | O(n×2) | O(1) | Named variables |
| Palindrome Substring | O(n²) | O(n) if only counting | Expand from center instead |
| Interleaving String | O(m×n) | O(n) | Single row |

---

## When You CANNOT Space-Optimize

1. **Need to reconstruct the path/solution** — You need the full table to backtrack
2. **Dependencies span many rows** — e.g., `dp[i][j]` depends on `dp[i-5][j-3]`
3. **Interval DP** — `dp[i][j]` depends on `dp[i+1][j-1]` (tricky diagonal dependencies)
4. **Need random access to any cell** — Some problems query arbitrary states

```
╔════════════════════════════════════════════════════════════════════════╗
║  INTERVIEW TIP:                                                       ║
║                                                                        ║
║  1. First write the full-table solution (easier, fewer bugs)         ║
║  2. Verify correctness                                                ║
║  3. THEN mention: "This can be space-optimized to O(n) because       ║
║     each row only depends on the previous row."                       ║
║  4. Only implement the optimization if asked or if time permits      ║
║                                                                        ║
║  The interviewer wants to know you KNOW about it, not necessarily    ║
║  that you code it perfectly under pressure.                           ║
╚════════════════════════════════════════════════════════════════════════╝
```
