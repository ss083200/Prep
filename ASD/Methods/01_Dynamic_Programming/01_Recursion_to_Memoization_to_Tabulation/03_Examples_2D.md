# 2D DP Examples: Recursion → Memoization → Tabulation

---

## Example 1: Coin Change II (LC #518)

**Problem:** Given coins `[1,2,5]` and amount `5`, count the number of **combinations** (not permutations) to make that amount.

### Why is this 2D?

In Coin Change I, order didn't matter (we just wanted min coins). Here, `[1,2,2]` and `[2,1,2]` should count as the **same** combination. To avoid duplicates, we need to track **which coins we're allowed to use** — that's a second state variable.

```
State: (index, remainingAmount)
  - index: which coin we're currently considering (only use coins[index..end])
  - remainingAmount: how much amount is left

Choice: Use coin[index] one more time, OR move to next coin
Base: remainingAmount == 0 → found one combination → return 1
      remainingAmount < 0 or index == n → return 0
```

### Step 1 — Recursion

```cpp
// RECURSION — exponential
int solve(vector<int>& coins, int index, int remaining) {
    if (remaining == 0) return 1;  // found a valid combination
    if (remaining < 0 || index == coins.size()) return 0;
    
    // Choice 1: Use coins[index] (stay at same index — can reuse)
    int useCoin = solve(coins, index, remaining - coins[index]);
    
    // Choice 2: Skip this coin type entirely (move to next)
    int skipCoin = solve(coins, index + 1, remaining);
    
    return useCoin + skipCoin;
}
// call: solve(coins, 0, amount)
```

```mermaid
flowchart TD
    A["solve(0, 5)<br/>considering coin 1"] --> B["Use coin 1<br/>solve(0, 4)"]
    A --> C["Skip coin 1<br/>solve(1, 5)"]
    B --> D["Use coin 1<br/>solve(0, 3)"]
    B --> E["Skip coin 1<br/>solve(1, 4)"]
    C --> F["Use coin 2<br/>solve(1, 3)"]
    C --> G["Skip coin 2<br/>solve(2, 5)"]
```

### Step 2 — Memoization

```cpp
// MEMOIZATION — O(n × amount)
int solve(vector<int>& coins, int index, int remaining, vector<vector<int>>& memo) {
    if (remaining == 0) return 1;
    if (remaining < 0 || index == coins.size()) return 0;
    if (memo[index][remaining] != -1) return memo[index][remaining];
    
    int useCoin = solve(coins, index, remaining - coins[index], memo);
    int skipCoin = solve(coins, index + 1, remaining, memo);
    
    memo[index][remaining] = useCoin + skipCoin;
    return memo[index][remaining];
}
```

### Step 3 — Tabulation

**4 Questions:**
1. **States?** → `index` (0..n) and `remaining` (0..amount) → 2D table `dp[n+1][amount+1]`
2. **Base case?** → `remaining == 0` returns 1 → `dp[any_index][0] = 1`
3. **Dependencies?**
   - `dp[index][remaining]` depends on `dp[index][remaining - coins[index]]` (same row, smaller column)
   - `dp[index][remaining]` depends on `dp[index + 1][remaining]` (next row, same column)
   → Need `index+1` filled before `index` → **loop index backward** (n-1 to 0)
   → Need `remaining - coin` filled before `remaining` → **loop remaining forward** (0 to amount)
4. **Answer?** → `dp[0][amount]`

```cpp
// TABULATION — O(n × amount)
int change(int amount, vector<int>& coins) {
    int n = coins.size();
    // dp[i][j] = number of ways to make amount j using coins[i..n-1]
    vector<vector<int>> dp(n + 1, vector<int>(amount + 1, 0));
    
    // Base case: amount 0 can always be made (empty combination)
    for (int i = 0; i <= n; i++) {
        dp[i][0] = 1;
    }
    
    // Fill: index from n-1 down to 0 (need dp[index+1] ready)
    //       remaining from 0 up to amount (need dp[index][remaining-coin] ready)
    for (int i = n - 1; i >= 0; i--) {
        for (int remaining = 1; remaining <= amount; remaining++) {
            // Skip this coin type
            int skipCoin = dp[i + 1][remaining];
            
            // Use this coin (if we can afford it)
            int useCoin = 0;
            if (remaining >= coins[i]) {
                useCoin = dp[i][remaining - coins[i]];
            }
            
            dp[i][remaining] = skipCoin + useCoin;
        }
    }
    
    return dp[0][amount];
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  coins = [1, 2, 5], amount = 5                                       ║
║                                                                        ║
║  Table dp[i][j] — i = coin index (row), j = amount (col):           ║
║                                                                        ║
║         amt:  0   1   2   3   4   5                                   ║
║  i=3 (end):  [1] [0] [0] [0] [0] [0]    ← no coins left             ║
║  i=2 (5):    [1] [0] [0] [0] [0] [1]    ← can only use coin 5       ║
║  i=1 (2):    [1] [0] [1] [0] [1] [1]    ← coins 2,5                 ║
║  i=0 (1):    [1] [1] [2] [2] [3] [4]    ← coins 1,2,5              ║
║                                            ↑ ANSWER = 4               ║
║                                                                        ║
║  4 ways: {1+1+1+1+1}, {1+1+1+2}, {1+2+2}, {5}                      ║
╚════════════════════════════════════════════════════════════════════════╝
```

### Space-Optimized (1D)

Since `dp[i]` only depends on `dp[i+1]` (previous row) and `dp[i]` itself (same row), we can collapse to 1D:

```cpp
int change(int amount, vector<int>& coins) {
    vector<int> dp(amount + 1, 0);
    dp[0] = 1;
    
    // Process each coin type (outer = coin, inner = amount)
    for (int coin : coins) {
        for (int remaining = coin; remaining <= amount; remaining++) {
            dp[remaining] += dp[remaining - coin];
        }
    }
    
    return dp[amount];
}
```

---

## Example 2: Interleaving String (LC #97)

**Problem:** Given `s1 = "aabcc"`, `s2 = "dbbca"`, `s3 = "aadbbcbcac"`. Can `s3` be formed by interleaving `s1` and `s2`?

### Why is this 2D?

We need to track: how much of `s1` have we used (`i`) AND how much of `s2` have we used (`j`). The position in `s3` is determined: `k = i + j`.

```
State: (i, j) where i = chars used from s1, j = chars used from s2
       Position in s3 is automatically i + j

Choice: Next char in s3 matches s1[i] → take from s1 (i+1, j)
        Next char in s3 matches s2[j] → take from s2 (i, j+1)

Base: i == m AND j == n → return true (used all of both strings)
```

### Step 1 — Recursion

```cpp
// RECURSION — O(2^(m+n))
bool solve(string& s1, string& s2, string& s3, int i, int j) {
    int k = i + j;  // current position in s3
    
    // Base: consumed all characters from both strings
    if (i == s1.size() && j == s2.size()) return true;
    
    bool canTakeS1 = false, canTakeS2 = false;
    
    // Try taking next char from s1
    if (i < s1.size() && s1[i] == s3[k]) {
        canTakeS1 = solve(s1, s2, s3, i + 1, j);
    }
    
    // Try taking next char from s2
    if (j < s2.size() && s2[j] == s3[k]) {
        canTakeS2 = solve(s1, s2, s3, i, j + 1);
    }
    
    return canTakeS1 || canTakeS2;
}
```

### Step 2 — Memoization

```cpp
// MEMOIZATION — O(m × n)
bool solve(string& s1, string& s2, string& s3, int i, int j, 
           vector<vector<int>>& memo) {
    if (i == s1.size() && j == s2.size()) return true;
    if (memo[i][j] != -1) return memo[i][j];
    
    int k = i + j;
    bool canTakeS1 = false, canTakeS2 = false;
    
    if (i < s1.size() && s1[i] == s3[k]) {
        canTakeS1 = solve(s1, s2, s3, i + 1, j, memo);
    }
    if (j < s2.size() && s2[j] == s3[k]) {
        canTakeS2 = solve(s1, s2, s3, i, j + 1, memo);
    }
    
    memo[i][j] = canTakeS1 || canTakeS2;
    return memo[i][j];
}
```

### Step 3 — Tabulation

**4 Questions:**
1. **States?** → `i` (0..m) and `j` (0..n) → 2D table `dp[m+1][n+1]`
2. **Base case?** → `dp[m][n] = true` (both strings fully consumed)
3. **Dependencies?**
   - `dp[i][j]` depends on `dp[i+1][j]` (next row) and `dp[i][j+1]` (next col)
   → Need larger indices filled first → **loop BACKWARD** on both `i` and `j`
4. **Answer?** → `dp[0][0]`

```cpp
// TABULATION — O(m × n)
bool isInterleave(string s1, string s2, string s3) {
    int m = s1.size(), n = s2.size();
    if (m + n != s3.size()) return false;
    
    // dp[i][j] = can s3[i+j..end] be formed by interleaving s1[i..end] and s2[j..end]?
    vector<vector<bool>> dp(m + 1, vector<bool>(n + 1, false));
    
    // Base case: both strings fully consumed
    dp[m][n] = true;
    
    // Fill backward: dp[i][j] depends on dp[i+1][j] and dp[i][j+1]
    for (int i = m; i >= 0; i--) {
        for (int j = n; j >= 0; j--) {
            if (i == m && j == n) continue;  // ← SKIP BASE CASE (already filled!)
            
            int k = i + j;  // position in s3
            
            // Try taking from s1
            if (i < m && s1[i] == s3[k] && dp[i + 1][j]) {
                dp[i][j] = true;
            }
            
            // Try taking from s2
            if (j < n && s2[j] == s3[k] && dp[i][j + 1]) {
                dp[i][j] = true;
            }
        }
    }
    
    return dp[0][0];
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  s1 = "aab", s2 = "axy", s3 = "aaxaby"                             ║
║                                                                        ║
║  dp[i][j] = can we interleave s1[i:] and s2[j:] to form s3[i+j:]?  ║
║                                                                        ║
║        j=0   j=1   j=2   j=3                                         ║
║  i=0 [ T ] [   ] [   ] [   ]    ← ANSWER at dp[0][0]               ║
║  i=1 [   ] [ T ] [   ] [   ]                                         ║
║  i=2 [   ] [   ] [ T ] [   ]                                         ║
║  i=3 [   ] [   ] [   ] [ T ]    ← BASE CASE dp[m][n] = true        ║
║                                                                        ║
║  Fill direction: from dp[3][3] backward to dp[0][0]                  ║
║                                                                        ║
║  KEY INSIGHT: The "continue" at (m,n) prevents overwriting           ║
║  the base case with false. Without it, since i=m means i<m is false, ║
║  and j=n means j<n is false, dp[m][n] would stay false (default).    ║
║  BUT we pre-filled it as true. The "continue" protects it.           ║
╚════════════════════════════════════════════════════════════════════════╝
```

> **This is exactly the situation from the user's insight:** The base case is pre-filled. The loop visits that cell. We must skip it so the recurrence logic doesn't overwrite it with the wrong value.

---

## Example 3: Target Sum (LC #494)

**Problem:** Given `nums = [1,1,1,1,1]`, target `3`. Assign + or - to each number. Count ways to reach target.

### Why is this 2D?

We need to track: which number we're at (`index`) AND what sum we've built so far (`currentSum`).

```
State: (index, currentSum)
Choice: Add nums[index] (+) or subtract nums[index] (-)
Base: index == n → return currentSum == target ? 1 : 0
```

### Step 1 — Recursion

```cpp
// RECURSION — O(2^n)
int solve(vector<int>& nums, int index, int currentSum, int target) {
    if (index == nums.size()) {
        return currentSum == target ? 1 : 0;
    }
    
    int addResult = solve(nums, index + 1, currentSum + nums[index], target);
    int subResult = solve(nums, index + 1, currentSum - nums[index], target);
    
    return addResult + subResult;
}
```

### Step 2 — Memoization

**Tricky:** `currentSum` can be negative! Use a map or offset the index.

```cpp
// MEMOIZATION — O(n × totalSum)
int solve(vector<int>& nums, int index, int currentSum, int target,
          map<pair<int,int>, int>& memo) {
    if (index == nums.size()) {
        return currentSum == target ? 1 : 0;
    }
    
    auto key = make_pair(index, currentSum);
    if (memo.count(key)) return memo[key];
    
    int addResult = solve(nums, index + 1, currentSum + nums[index], target, memo);
    int subResult = solve(nums, index + 1, currentSum - nums[index], target, memo);
    
    memo[key] = addResult + subResult;
    return memo[key];
}
```

### Step 3 — Tabulation

**4 Questions:**
1. **States?** → `index` (0..n) and `currentSum` (-totalSum..+totalSum)
   → 2D table with offset: `dp[n+1][2*totalSum + 1]`, where column `j` represents sum `j - totalSum`
2. **Base case?** → `dp[n][target + offset] = 1`
3. **Dependencies?** → `dp[index][sum]` depends on `dp[index+1][sum + nums[index]]` and `dp[index+1][sum - nums[index]]`
   → Need `index+1` ready → **loop index backward**
4. **Answer?** → `dp[0][0 + offset]` (start at index 0, sum 0)

```cpp
// TABULATION — O(n × totalSum)
int findTargetSumWays(vector<int>& nums, int target) {
    int n = nums.size();
    int totalSum = 0;
    for (int num : nums) totalSum += num;
    
    if (abs(target) > totalSum) return 0;
    
    int offset = totalSum;  // shift so index 0 represents sum = -totalSum
    int colSize = 2 * totalSum + 1;
    
    // dp[i][j] = ways to reach sum (j - offset) using nums[i..n-1]
    vector<vector<int>> dp(n + 1, vector<int>(colSize, 0));
    
    // Base case: at index n, only sum == target gives 1 way
    dp[n][target + offset] = 1;
    
    // Fill backward on index
    for (int i = n - 1; i >= 0; i--) {
        for (int sumIdx = 0; sumIdx < colSize; sumIdx++) {
            int currentSum = sumIdx - offset;  // actual sum value
            
            // Add nums[i]: next sum = currentSum + nums[i]
            int addIdx = sumIdx + nums[i];
            if (addIdx < colSize) {
                dp[i][sumIdx] += dp[i + 1][addIdx];
            }
            
            // Subtract nums[i]: next sum = currentSum - nums[i]
            int subIdx = sumIdx - nums[i];
            if (subIdx >= 0) {
                dp[i][sumIdx] += dp[i + 1][subIdx];
            }
        }
    }
    
    return dp[0][0 + offset];  // start at sum=0 (index in table = offset)
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  nums = [1, 1, 1], target = 1, totalSum = 3, offset = 3             ║
║                                                                        ║
║  Column:  sum=-3  -2  -1   0   1   2   3                             ║
║  Index:    [0]  [1] [2] [3] [4] [5] [6]                              ║
║                                                                        ║
║  dp[3]:   [ 0] [ 0] [ 0] [ 0] [ 1] [ 0] [ 0]   base: target=1       ║
║                                                        at col 1+3=4   ║
║                                                                        ║
║  dp[2]:   [ 0] [ 0] [ 0] [ 1] [ 0] [ 1] [ 0]                        ║
║     sum=0: add→dp[3][0+1]=dp[3][4]=1; sub→dp[3][0-1]=dp[3][2]=0 →1  ║
║     sum=2: add→dp[3][2+1]=dp[3][6]=0; sub→dp[3][2-1]=dp[3][4]=1 →1  ║
║                                                                        ║
║  dp[1]:   [ 0] [ 0] [ 1] [ 0] [ 2] [ 0] [ 1]                        ║
║                                                                        ║
║  dp[0]:   [ 0] [ 1] [ 0] [ 3] [ 0] [ 3] [ 0]                        ║
║                              ↑ dp[0][3] = dp[0][offset] = 3           ║
║                                                                        ║
║  3 ways: +1+1-1, +1-1+1, -1+1+1  ✓                                  ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Pattern Summary: 2D Problems

| Problem | State (i, j) | Base | i depends on | j depends on | Loop i | Loop j | Answer |
|---------|-------------|------|-------------|-------------|--------|--------|--------|
| Coin Change II | (coinIdx, amount) | dp[any][0]=1 | dp[i+1][j] | dp[i][j-coin] | Backward | Forward | dp[0][amt] |
| Interleaving | (pos_s1, pos_s2) | dp[m][n]=true | dp[i+1][j] | dp[i][j+1] | Backward | Backward | dp[0][0] |
| Target Sum | (index, sum) | dp[n][target]=1 | dp[i+1][...] | — | Backward | Any | dp[0][offset] |
| Edit Distance | (pos_s1, pos_s2) | dp[m][j]=n-j, dp[i][n]=m-i | dp[i+1][j], dp[i][j+1], dp[i+1][j+1] | mixed | Backward | Backward | dp[0][0] |
| LCS | (pos_s1, pos_s2) | dp[m][j]=0, dp[i][n]=0 | dp[i+1][j+1], dp[i+1][j], dp[i][j+1] | mixed | Backward | Backward | dp[0][0] |

---

## The "Continue" Pattern — When to Skip Base Cases

```
╔════════════════════════════════════════════════════════════════════════╗
║  RULE: If your loop visits a cell you pre-filled, ask:               ║
║                                                                        ║
║  "Will the recurrence logic produce the correct value for this cell?"║
║                                                                        ║
║  • If YES (e.g., dp[any][0] = 1 and the recurrence also gives 1)    ║
║    → No continue needed (harmless recomputation)                     ║
║                                                                        ║
║  • If NO (e.g., dp[m][n] = true but recurrence would give false      ║
║    because both i<m and j<n conditions fail)                         ║
║    → ADD continue (or structure loop to not visit that cell)         ║
║                                                                        ║
║  Examples that NEED continue/skip:                                    ║
║  • Interleaving String: dp[m][n] = true (recurrence would give false)║
║  • Regular Expression: dp[m][n] = true (same issue)                  ║
║  • Wildcard Matching: dp[m][n] = true (same issue)                   ║
║                                                                        ║
║  Examples that DON'T need continue:                                   ║
║  • Coin Change II: dp[i][0] = 1 (recurrence: 0+0=0 vs 1, so we     ║
║    actually do need to pre-fill and skip OR just initialize first)   ║
║  • LCS: dp[m][j]=0, dp[i][n]=0 (these are boundary rows, loop       ║
║    naturally stops before them if we loop i=m-1..0, j=n-1..0)        ║
╚════════════════════════════════════════════════════════════════════════╝
```
